# Deep Modules

From "A Philosophy of Software Design" by John Ousterhout.

A module's value comes from the ratio of what it hides to what it exposes. The best modules hide the most complexity behind the simplest possible interface.

---

## Deep vs Shallow

**Deep module** = small interface + large implementation

```
┌──────────────────────────────┐
│       Small Interface        │  ← Few methods, simple parameters, obvious semantics
├──────────────────────────────┤
│                              │
│      Deep Implementation     │  ← Complex logic, edge cases, coordination — all hidden
│                              │
└──────────────────────────────┘
```

**Shallow module** = large interface + thin implementation (avoid)

```
┌──────────────────────────────────────┐
│          Large Interface             │  ← Many methods, complex parameters
├──────────────────────────────────────┤
│    Thin implementation — passthrough │
└──────────────────────────────────────┘
```

A shallow module transfers complexity to every caller. Instead of hiding one decision inside the module, it forces every caller to make that decision themselves.

---

## What Deep Looks Like in Java

```java
// SHALLOW: the caller must understand transaction lifecycle, DTOs, and
// the exact sequence of insert operations to use this interface
interface OrderPersistence {
    void              beginTransaction();
    Order             insertOrderRecord(OrderDto dto);
    void              insertLineItems(List<LineItemDto> lineItems);
    void              updateInventoryAllocations(List<AllocationDto> allocations);
    void              commitTransaction();
    void              rollbackTransaction();
}

// DEEP: the caller states intent in one call; all coordination is hidden inside
interface OrderRepository {
    Order           save(Order order);            // handles transaction, line items,
                                                  // inventory allocation — internally
    Optional<Order> findById(OrderId id);
}
```

The shallow version forces every caller to implement the same transaction-management boilerplate. The deep version hides it once, correctly.

The deep version is also directly connected to:
- **ISP** — the interface exposes only what callers need
- **SRP** — persistence coordination is one responsibility, hidden inside one class
- **DIP** — callers depend on `OrderRepository`, not on `TransactionManager` or DTO types

---

## Questions to Ask When Designing a Java Interface

1. **Can I reduce the number of methods?**
   Does `OrderRepository` need `count()`, `existsById()`, and `deleteExpired()` — or do only some callers need those? Split into narrower interfaces by caller (ISP).

2. **Can I simplify the parameters?**
   Instead of `findOrders(String customerId, String status, LocalDate from, LocalDate to, int pageSize, int pageOffset)`, could a `OrderSearchRequest` record carry all of that? Records are the Java 21 answer to parameter objects.

3. **Can I hide more coordination inside?**
   If callers must call `beginTransaction()`, `insert()`, `commit()` in exactly the right order, that sequence belongs inside the module, not in every caller.

4. **Must callers call multiple methods in a specific order?**
   If yes, the module is leaking its state machine. Encapsulate the sequence behind a single method.

---

## Painful Test Setup = Shallow Module

In a TDD cycle, painful `@BeforeEach` setup is the primary signal that a module is too shallow — it is exposing coordination that should be internal.

```java
// TEST SETUP FOR A SHALLOW MODULE:
// The test must construct all the internals that OrderPersistence exposes
@BeforeEach
void setUp() {
    dataSource          = TestDataSourceFactory.h2();
    transactionManager  = new JdbcTransactionManager(dataSource);
    orderMapper         = new OrderRowMapper();
    lineItemMapper      = new LineItemRowMapper();
    inventoryAllocator  = new InventoryAllocator(dataSource);

    // After constructing all that, we can test OrderPersistence...
    // which just coordinates those same objects
    persistence = new OrderPersistenceImpl(
        transactionManager, orderMapper, lineItemMapper, inventoryAllocator
    );
}

// TEST SETUP FOR A DEEP MODULE:
// The test provides what it conceptually needs
@BeforeEach
void setUp() {
    orderRepository = new InMemoryOrderRepository();
    // Done. All the coordination is inside the module where it belongs.
}
```

When `@BeforeEach` grows to construct many collaborators just to test one class, ask: _should these collaborators be hidden inside the module rather than threaded through its public interface?_

---

## Applying This to Java 21 Design

### Sealed types are a depth tool

A `sealed interface` with record subtypes lets the module express all outcomes through one return type, hiding internal branching from callers:

```java
// SHALLOW: caller must know all three exception types and handle them separately
class OrderService {
    PlacedOrder place(CreateOrderRequest r) throws ValidationException,
                                                   InsufficientStockException,
                                                   PaymentDeclinedException { ... }
}

// DEEP: one return type, all outcomes expressed; caller handles them in one place
sealed interface OrderResult permits OrderPlaced, OrderFailed {}
record OrderPlaced(String confirmationId, Money total)  implements OrderResult {}
record OrderFailed(FailureReason reason, String message) implements OrderResult {}

class OrderService {
    OrderResult place(CreateOrderRequest request) { ... }  // never throws
}

// Caller — exhaustive switch, no try/catch, no knowledge of internal exception types
return switch (orderService.place(request)) {
    case OrderPlaced p  -> ResponseEntity.ok(toDto(p));
    case OrderFailed f  -> ResponseEntity.unprocessableEntity().body(f.reason());
};
```

### Records replace parameter objects

Wide method signatures are a form of shallow interface. Records collapse them:

```java
// SHALLOW: five separate parameters — callers depend on ordering
Money calculateShipping(
    String destinationCountry,
    double weightKg,
    boolean isExpress,
    boolean isFragile,
    String carrierCode
)

// DEEP: one record — callers depend on named fields, order is irrelevant
record ShippingRequest(
    CountryCode destination,
    Weight      weight,
    boolean     express,
    boolean     fragile,
    CarrierCode carrier
) {}

Money calculateShipping(ShippingRequest request)
```

---

## Connection to SOLID

| Deep-modules principle | SOLID equivalent |
|---|---|
| Small interface | **ISP** — callers depend only on what they use |
| Single coordinated responsibility | **SRP** — one reason to change |
| Hides decision about *how* to do something | **OCP** — callers depend on the result, not the algorithm |
| Interface defined by what callers need | **DIP** — interface is a port owned by the caller, not the implementor |
