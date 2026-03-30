# Refactoring

Refactor only after all tests are GREEN. The golden rule: **change structure, not behavior**. If any test goes red during a refactor, you accidentally changed behavior — undo and try again.

The tests are your safety net. If refactoring breaks them, either the refactor changed behavior, or the tests were testing implementation details. Fix whichever is wrong.

---

## When to Refactor

After each RED → GREEN cycle, scan the new code:

- [ ] Is there duplication? (DRY — applies to production code, not test assertions)
- [ ] Does any class have more than one reason to change? (SRP violation)
- [ ] Would adding a new variant require modifying this class? (OCP violation)
- [ ] Does any interface expose methods the caller doesn't use? (ISP violation)
- [ ] Does any class construct its own dependencies with `new`? (DIP violation)
- [ ] Is the interface wider than the implementation is deep? (see [deep-modules.md](deep-modules.md))

Address one issue at a time. Run tests after each atomic step.

---

## SOLID-Driven Refactoring

### SRP: Extract Class

Signal: `@BeforeEach` constructs many unrelated collaborators, or the test file has unrelated test groups.

```java
// BEFORE: OrderService validates, charges, and notifies — three reasons to change
class OrderService {
    PlacedOrder place(CreateOrderRequest request) {
        // validation logic — 20 lines
        // payment processing — 15 lines
        // notification dispatch — 10 lines
    }
}

// AFTER: each responsibility is a separate, independently-testable class
class OrderValidator {
    ValidationResult validate(CreateOrderRequest request) { ... }
}

class PaymentService {
    PaymentResult charge(CustomerId id, Money amount) { ... }
}

class OrderNotifier {
    void sendConfirmation(PlacedOrder order) { ... }
}

class OrderService {
    private final OrderValidator  validator;
    private final PaymentService  paymentService;
    private final OrderNotifier   notifier;
    private final OrderRepository repository;

    PlacedOrder place(CreateOrderRequest request) {
        validator.validate(request).orThrow();
        PaymentResult payment = paymentService.charge(request.customerId(), request.total());
        PlacedOrder   order   = repository.save(Order.from(request, payment));
        notifier.sendConfirmation(order);
        return order;
    }
}
```

Tests for `OrderService` only verify orchestration. Each extracted class has its own small test file with a focused setup.

### OCP: Introduce Strategy

Signal: adding a new variant requires editing an existing class and its tests.

```java
// BEFORE: new customer tier = edit PricingService = risk of regression
class PricingService {
    Money price(Product product, Customer customer) {
        if (customer.isVip())     return product.basePrice().multiply(0.70);
        if (customer.isStudent()) return product.basePrice().multiply(0.85);
        return product.basePrice();
    }
}

// AFTER: new tier = new class; PricingService and its tests never change
@FunctionalInterface
interface PricingPolicy {
    Money apply(Money basePrice, Customer customer);
}

class VipPricingPolicy      implements PricingPolicy {
    @Override
    public Money apply(Money basePrice, Customer customer) { return basePrice.multiply(0.70); }
}

class StudentPricingPolicy  implements PricingPolicy { ... }
class StandardPricingPolicy implements PricingPolicy { ... }

class PricingService {
    private final PricingPolicy policy;

    PricingService(PricingPolicy policy) { this.policy = policy; }

    Money price(Product product, Customer customer) {
        return policy.apply(product.basePrice(), customer);
    }
}
```

Each policy has its own focused test. `PricingService` tests inject a lambda:

```java
@Test
@DisplayName("applies the configured policy to the base price")
void appliesConfiguredPolicyToBasePrice() {
    PricingPolicy doublePrice = (basePrice, customer) -> basePrice.multiply(2.0);
    PricingService service    = new PricingService(doublePrice);

    Money result = service.price(WIDGET, STANDARD_CUSTOMER);

    assertThat(result).isEqualTo(WIDGET.basePrice().multiply(2.0));
}
```

### OCP: Decorator for Cross-Cutting Concerns

Use Decorator to add behaviour (logging, caching, retries) without modifying the base class:

```java
// Logging decorator — adds audit without changing OrderService
class AuditingOrderRepository implements OrderRepository {
    private final OrderRepository delegate;
    private final AuditLog        auditLog;

    AuditingOrderRepository(OrderRepository delegate, AuditLog auditLog) {
        this.delegate = delegate;
        this.auditLog = auditLog;
    }

    @Override
    public Order save(Order order) {
        Order saved = delegate.save(order);
        auditLog.record(new OrderSavedEvent(saved.id()));
        return saved;
    }

    @Override
    public Optional<Order> findById(OrderId id) {
        return delegate.findById(id);
    }
}
```

Test the decorator in isolation — inject a fake delegate, verify delegation and the cross-cutting behaviour:

```java
@Test
@DisplayName("records audit event after successful save")
void recordsAuditEventAfterSuccessfulSave() {
    InMemoryOrderRepository  delegate  = new InMemoryOrderRepository();
    List<OrderSavedEvent>    events    = new ArrayList<>();
    AuditLog                 auditLog  = event -> events.add((OrderSavedEvent) event);
    AuditingOrderRepository  repo      = new AuditingOrderRepository(delegate, auditLog);

    Order saved = repo.save(new Order(CUSTOMER_ID, List.of(WIDGET_ITEM)));

    assertThat(events).hasSize(1);
    assertThat(events.get(0).orderId()).isEqualTo(saved.id());
}
```

### ISP: Split Wide Interfaces

Signal: mock or fake must stub methods the subject under test never calls.

```java
// BEFORE: OrderService only reads; it depends on delete and admin methods
interface OrderRepository {
    Order           save(Order order);
    Optional<Order> findById(OrderId id);
    List<Order>     findByCustomer(CustomerId id);
    void            deleteExpired();
    long            countAll();
}

// AFTER: split by caller; a JPA class can implement both
interface OrderWriter {
    Order save(Order order);
}

interface OrderReader {
    Optional<Order> findById(OrderId id);
    List<Order>     findByCustomer(CustomerId id);
}

// OrderService only depends on what it uses
class OrderService {
    OrderService(OrderWriter writer, OrderReader reader) { ... }
}
```

Test fakes now implement only the interface the subject needs — no empty stub methods.

---

## Java 21 Refactoring Moves

### Primitive obsession → records

Replace raw `String`, `long`, and `double` parameters with named, typed, immutable value objects.

```java
// BEFORE: positional argument errors are silent at the call site
void place(String customerId, String sku, int quantity, double unitPrice) { ... }

// AFTER: named, typed, immutable — wrong-argument errors surface at compile time
record CustomerId(String value) {}
record Sku(String value) {}
record Quantity(int value) {
    Quantity { if (value < 1) throw new IllegalArgumentException("quantity must be positive"); }
}
record Money(BigDecimal amount, Currency currency) {
    static Money of(String amount) {
        return new Money(new BigDecimal(amount), Currency.getInstance("USD"));
    }
    Money add(Money other) { return new Money(amount.add(other.amount), currency); }
    Money multiply(double factor) { return new Money(amount.multiply(BigDecimal.valueOf(factor)), currency); }
}
record LineItem(Sku sku, Quantity quantity, Money unitPrice) {
    Money total() { return unitPrice.multiply(quantity.value()); }
}
record CreateOrderRequest(CustomerId customerId, List<LineItem> items) {}
```

Records give `equals`, `hashCode`, and `toString` for free — test assertions become straightforward:

```java
assertThat(result.total()).isEqualTo(Money.of("70.00"));
```

### Sealed types + exhaustive switch

Eliminate fragile `instanceof` chains. Sealed types make the compiler enforce exhaustive handling at every switch site — adding a new subtype produces a compile error at every place that doesn't handle it.

```java
// BEFORE: fragile; silently ignores new subtypes
if (result instanceof SuccessResult s) {
    return ResponseEntity.ok(s.order());
} else if (result instanceof FailureResult f) {
    return ResponseEntity.unprocessableEntity().body(f.reason());
}
// Bug: what if a new subtype is added? This silently returns null.

// AFTER: sealed + exhaustive switch — new subtype = compile error here
sealed interface OrderResult permits OrderPlaced, OrderFailed {}
record OrderPlaced(Order order, String confirmationId) implements OrderResult {}
record OrderFailed(FailureReason reason, String message)  implements OrderResult {}

return switch (result) {
    case OrderPlaced p  -> ResponseEntity.ok(toDto(p));
    case OrderFailed f  -> ResponseEntity.unprocessableEntity().body(f.reason());
    // No default needed — compiler verifies exhaustiveness
};
```

### Long method → composed private methods

Each private method should do one thing at one level of abstraction. The public method should read like a specification:

```java
// BEFORE: mixed levels of abstraction in one method body
public PlacedOrder place(CreateOrderRequest request) {
    if (request == null) throw new IllegalArgumentException("request must not be null");
    if (request.items().isEmpty()) return fail(EMPTY_ORDER);
    var stock = inventoryService.checkStock(request.items());
    if (!stock.isAvailable()) return fail(OUT_OF_STOCK);
    var payment = paymentGateway.charge(request.customerId(), request.total());
    if (payment.declined()) return fail(PAYMENT_DECLINED);
    return repository.save(Order.from(request, payment));
}

// AFTER: top level reads as a specification; each step is named and single-level
public PlacedOrder place(CreateOrderRequest request) {
    validate(request);
    ensureStockAvailable(request.items());
    PaymentResult payment = chargePayment(request);
    return persist(request, payment);
}

private void validate(CreateOrderRequest request) {
    Objects.requireNonNull(request, "request must not be null");
    if (request.items().isEmpty()) throw new InvalidOrderException(EMPTY_ORDER);
}

private void ensureStockAvailable(List<LineItem> items) {
    StockCheck stock = inventoryService.checkStock(items);
    if (!stock.isAvailable()) throw new InsufficientStockException(stock.shortfall());
}
```

### Guard clauses — flatten nesting

Replace nested conditionals with early returns. The happy path stays unindented.

```java
// BEFORE: happy path buried under three levels of nesting
public OrderResult process(Order order) {
    if (order != null) {
        if (order.hasItems()) {
            if (inventoryService.hasStock(order)) {
                return confirmOrder(order);  // buried
            }
        }
    }
    return OrderResult.failure(INVALID_ORDER);
}

// AFTER: fail fast; happy path unindented
public OrderResult process(Order order) {
    Objects.requireNonNull(order, "order must not be null");
    if (!order.hasItems())                    return OrderResult.failure(EMPTY_ORDER);
    if (!inventoryService.hasStock(order))    return OrderResult.failure(OUT_OF_STOCK);

    return confirmOrder(order);
}
```

### Mutable state → immutable `with`-style records

Use copy-on-change records instead of setters. Tests can build exact states inline without managing mutation order.

```java
record Order(OrderId id, OrderStatus status, Money total, CustomerId customerId) {

    static Order pending(CustomerId customerId, Money total) {
        return new Order(OrderId.unassigned(), OrderStatus.PENDING, total, customerId);
    }

    Order withId(OrderId newId)   { return new Order(newId,   status,             total, customerId); }
    Order confirm()               { return new Order(id,      OrderStatus.CONFIRMED, total, customerId); }
    Order cancel()                { return new Order(id,      OrderStatus.CANCELLED, total, customerId); }
}

// Test: state is exact and explicit — no mutation to track
@Test
@DisplayName("confirmed order retains original total")
void confirmedOrderRetainsOriginalTotal() {
    Order pending   = Order.pending(CUSTOMER_ID, Money.of("99.99"));
    Order confirmed = pending.confirm();

    assertThat(confirmed.status()).isEqualTo(OrderStatus.CONFIRMED);
    assertThat(confirmed.total()).isEqualTo(pending.total());  // total unchanged
}
```

### Magic literals → enums and named constants

```java
// BEFORE: stringly-typed — typos are silent runtime bugs
if (status.equals("PENDING"))  { ... }
order.setType("DIGITAL");

// AFTER: compiler-checked, IDE-navigable, self-documenting
enum OrderStatus  { PENDING, CONFIRMED, SHIPPED, CANCELLED }
enum DeliveryType { PHYSICAL, DIGITAL }

if (status == OrderStatus.PENDING) { ... }
order.setDeliveryType(DeliveryType.DIGITAL);
```

---

## DRY in Tests vs Production Code

**DRY applies to production code.** Tests are intentionally explicit. Repetition in tests is often a feature — each test tells a complete, self-contained story.

```java
// BAD: over-abstracted — what is being tested? What is the expected outcome?
@Test
void testScenarioA() {
    runScenario(SCENARIO_A);
    assertOutcome(SCENARIO_A_EXPECTED);
}

// GOOD: explicit Arrange-Act-Assert — the test is its own documentation
@Test
@DisplayName("order is rejected when customer has exceeded their credit limit")
void orderRejectedWhenCustomerExceedsCreditLimit() {
    // Arrange
    var customer = Customer.withCreditLimit(Money.of("100.00"));
    var request  = new CreateOrderRequest(
        customer.id(),
        List.of(new LineItem(WIDGET_SKU, Quantity.of(1), Money.of("150.00")))
    );

    // Act
    OrderResult result = orderService.place(request);

    // Assert
    assertThat(result).isInstanceOf(OrderFailed.class);
    assertThat(((OrderFailed) result).reason()).isEqualTo(FailureReason.CREDIT_LIMIT_EXCEEDED);
}
```

Put shared setup in `@BeforeEach` only when it is *invariant* across every test in the class. If only some tests need it, construct inline.

---

## Refactor Scope Per Cycle

After each RED → GREEN cycle, refactor only what the new test revealed. A green test is not a license to rewrite adjacent code. Keep the blast radius small so the tests stay your safety net.

```
Each cycle:
  RED       write one failing test
  GREEN     write minimum code to pass
  REFACTOR  clean up what this test revealed

Never combine RED and REFACTOR.
Never refactor while any test is failing.
```
