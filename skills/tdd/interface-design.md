# Interface Design for Testability

Good interfaces make testing natural. Painful test setup is a design signal — a SOLID principle is being violated. Fix the design; don't work around it with reflection or a container.

---

## 1. DIP — Depend on abstractions, not implementations

Declare dependencies as interfaces (ports) and inject them through the constructor. Tests provide their own implementations without reflection or a DI container.

```java
// TESTABLE: depends on the port, test provides the implementation
class OrderService {
    private final PaymentGateway  paymentGateway;
    private final OrderRepository orderRepository;

    // Package-private constructor for tests; Spring/CDI uses this same constructor
    OrderService(PaymentGateway paymentGateway, OrderRepository orderRepository) {
        this.paymentGateway  = paymentGateway;
        this.orderRepository = orderRepository;
    }
}

// HARD TO TEST: creates its own collaborator — test can't intercept it
class OrderService {
    private final PaymentGateway paymentGateway = new StripeGateway(); // DIP violation
}
```

**Prefer constructor injection** over `@Autowired` on fields:
- All dependencies are visible in the constructor signature
- Tests construct the subject with `new OrderService(mockGateway, fakeRepo)` — no Spring context needed
- The class cannot be instantiated in an invalid state (no partially-initialised objects)

---

## 2. SRP — One responsibility means one thing to test

A class with a single responsibility has a focused interface. Test setup is small because the class only depends on what it actually needs.

```java
// BAD: one class, three responsibilities — three test setups to manage,
// and three unrelated reasons for the class to change
class OrderManager {
    void validateOrder(Order order)          { ... }  // responsibility 1
    void chargeCustomer(Order order)         { ... }  // responsibility 2
    void sendConfirmationEmail(Order order)  { ... }  // responsibility 3
}

// GOOD: each class has one responsibility, each is independently testable
class OrderValidator { ValidationResult validate(CreateOrderRequest r) { ... } }
class PaymentService { PaymentResult    charge(CustomerId id, Money amount) { ... } }
class OrderNotifier  { void sendConfirmation(PlacedOrder order) { ... } }

// Orchestrator — its only job is coordination; tests inject doubles for each collaborator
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

---

## 3. OCP — Open for extension, closed for modification

New behaviour should be added as new code, not by editing existing classes. The Strategy and Decorator patterns are the primary tools.

```java
// OCP VIOLATION: adding a new customer tier requires editing this method
class PricingService {
    Money price(Product product, Customer customer) {
        if (customer.isVip())     return product.basePrice().multiply(0.70);
        if (customer.isStudent()) return product.basePrice().multiply(0.85);
        return product.basePrice();
    }
}

// OCP-COMPLIANT: new tier = new class, PricingService is never modified
@FunctionalInterface
interface PricingPolicy {
    Money apply(Money basePrice, Customer customer);
}

class VipPricingPolicy      implements PricingPolicy {
    @Override
    public Money apply(Money basePrice, Customer customer) {
        return basePrice.multiply(0.70);
    }
}

class StudentPricingPolicy  implements PricingPolicy { ... }
class StandardPricingPolicy implements PricingPolicy { ... }

class PricingService {
    private final PricingPolicy policy;

    PricingService(PricingPolicy policy) {
        this.policy = policy;
    }

    Money price(Product product, Customer customer) {
        return policy.apply(product.basePrice(), customer);
    }
}
```

`PricingService` tests are trivial — inject a lambda. Policy tests are small and focused. Neither needs to change when a new tier is added.

---

## 4. ISP — Interfaces belong to their callers, not their implementations

Define an interface by what the caller actually uses, not by everything the implementation can do. Wide interfaces force test doubles to implement methods that the subject under test never calls.

```java
// BAD: OrderService only reads; it is forced to depend on write and admin methods
interface OrderRepository {
    Order             save(Order order);
    Optional<Order>   findById(OrderId id);
    List<Order>       findByCustomer(CustomerId id);
    List<Order>       findByDateRange(LocalDate from, LocalDate to);
    void              deleteExpired();
    long              countAll();
}

// GOOD: one interface per caller role — a single class can implement all of them
interface OrderWriter {
    Order save(Order order);
}

interface OrderReader {
    Optional<Order> findById(OrderId id);
    List<Order>     findByCustomer(CustomerId id);
}

interface OrderAdminRepository extends OrderWriter, OrderReader {
    List<Order> findByDateRange(LocalDate from, LocalDate to);
    void        deleteExpired();
    long        countAll();
}

// OrderService only declares what it uses
class OrderService {
    OrderService(OrderWriter writer, OrderReader reader) { ... }
}
```

Test fakes now only implement the interface the subject uses — no empty method stubs throwing `UnsupportedOperationException`.

Mark single-method interfaces as `@FunctionalInterface` — this enables lambda implementations in tests with no boilerplate:

```java
@FunctionalInterface
interface PricingPolicy {
    Money apply(Money basePrice, Customer customer);
}

// In tests — no mock or fake class needed
PricingPolicy noDiscount  = (price, customer) -> price;
PricingPolicy halfOff     = (price, customer) -> price.multiply(0.50);
PricingPolicy vipDiscount = (price, customer) ->
    customer.isVip() ? price.multiply(0.70) : price;
```

---

## 5. LSP — Implementations must honour the contract

Any implementation of an interface must be substitutable for any other without breaking callers or tests. LSP violations surface when:
- A specific implementation is required for a test to pass
- An in-memory fake behaves differently from the real implementation

```java
// LSP VIOLATION: this fake throws for premium orders;
// tests that use it will pass while production (with a real repo) will fail
class InMemoryOrderRepository implements OrderRepository {
    @Override
    public Order save(Order order) {
        if (order.isPremium()) throw new UnsupportedOperationException(); // breaks LSP
        // ...
    }
}
```

If a fake must behave differently from the production implementation, the *contract* is ambiguous — fix the interface, not the fake. Write contract tests and run them against all implementations:

```java
// Contract test — both InMemoryOrderRepository and JpaOrderRepository must pass this
abstract class OrderRepositoryContractTest {

    abstract OrderRepository repository();

    @Test
    @DisplayName("saved order is retrievable by its assigned id")
    void savedOrderIsRetrievableByAssignedId() {
        Order saved = repository().save(new Order(CUSTOMER_ID, List.of(WIDGET_ITEM)));
        assertThat(repository().findById(saved.id())).contains(saved);
    }
}

class InMemoryOrderRepositoryTest extends OrderRepositoryContractTest {
    @Override OrderRepository repository() { return new InMemoryOrderRepository(); }
}

class JpaOrderRepositoryTest extends OrderRepositoryContractTest {
    @Override OrderRepository repository() { return new JpaOrderRepository(dataSource); }
}
```

---

## 6. Command-Query Separation — return results, don't mutate arguments

A method either returns a value (query) or changes state (command) — not both. Queries are trivially testable: call the method, assert the return value.

```java
// TESTABLE: returns a value, nothing else to inspect
Discount calculateDiscount(Cart cart) { ... }

// HARDER TO TEST: mutates the argument — test must inspect side-effected state
void applyDiscount(Cart cart) {
    cart.setTotal(cart.getTotal().minus(computeDiscount(cart)));
}
```

When a command *must* produce a side effect (persist, notify, publish), isolate it behind a narrow interface so tests can substitute:

```java
@FunctionalInterface
interface OrderEventPublisher {
    void publish(OrderPlacedEvent event);
}
```

---

## 7. Use `Optional<T>` — never return null from a query

Returning `null` creates an implicit second return type. Test authors may not discover the null path. `Optional<T>` makes absence explicit and forces callers to handle it.

```java
// BAD: null is a silent second return type
User findById(UserId id) {
    return store.get(id); // returns null if missing — callers must know this
}

// GOOD: absence is explicit in the type
Optional<User> findById(UserId id) {
    return Optional.ofNullable(store.get(id));
}

// In test — assert clearly on both paths
assertThat(repository.findById(EXISTING_ID)).isPresent();
assertThat(repository.findById(MISSING_ID)).isEmpty();
```

---

## 8. Inject `Clock` and `IdGenerator` — never call static time or random

Calling `LocalDateTime.now()`, `Instant.now()`, or `UUID.randomUUID()` inside business logic makes tests non-repeatable (violates F.I.R.S.T. Repeatable). Inject `java.time.Clock` and a typed `IdGenerator` interface.

```java
@FunctionalInterface
interface InvoiceIdGenerator {
    InvoiceId next();
}

class InvoiceService {
    private final Clock              clock;
    private final InvoiceIdGenerator idGenerator;

    InvoiceService(Clock clock, InvoiceIdGenerator idGenerator) {
        this.clock       = clock;
        this.idGenerator = idGenerator;
    }

    Invoice generate(Order order) {
        return new Invoice(
            idGenerator.next(),
            LocalDateTime.now(clock),
            order.total()
        );
    }
}

// In test — fixed, deterministic, no flakiness
class InvoiceServiceTest {

    private static final Instant FIXED_INSTANT =
        Instant.parse("2026-01-15T10:00:00Z");

    private final Clock              clock       =
        Clock.fixed(FIXED_INSTANT, ZoneOffset.UTC);
    private final InvoiceIdGenerator idGenerator =
        () -> InvoiceId.of("INV-001");          // lambda — @FunctionalInterface enables this
    private final InvoiceService     service     =
        new InvoiceService(clock, idGenerator);

    @Test
    @DisplayName("generated invoice carries the current timestamp")
    void generatedInvoiceCarriesCurrentTimestamp() {
        Invoice invoice = service.generate(ORDER);
        assertThat(invoice.issuedAt())
            .isEqualTo(LocalDateTime.ofInstant(FIXED_INSTANT, ZoneOffset.UTC));
    }
}
```

---

## 9. Ports and Adapters — where interfaces live

Define interfaces (ports) in the domain. Implement them (adapters) outside the domain. The domain must never import any framework class.

```
com.example.orders
  ├── domain/
  │   ├── OrderService.java            ← application logic (pure Java)
  │   ├── Order.java                   ← domain entity / record
  │   ├── port/
  │   │   ├── OrderRepository.java     ← port (interface)
  │   │   ├── PaymentGateway.java      ← port (interface)
  │   │   └── OrderEventPublisher.java ← port (interface)
  └── adapter/
      ├── persistence/
      │   └── JpaOrderRepository.java  ← implements OrderRepository (uses Spring Data)
      ├── payment/
      │   └── StripePaymentGateway.java ← implements PaymentGateway (uses Stripe SDK)
      └── messaging/
          └── KafkaOrderEventPublisher.java ← implements OrderEventPublisher (uses Kafka)
```

Tests for `OrderService` use in-memory fakes or Mockito mocks for the ports. Integration tests wire real adapters. The domain package never imports `org.springframework`, `jakarta.persistence`, or any third-party framework.

---

## Summary

| SOLID Principle | Pain signal in test | Fix |
|---|---|---|
| **SRP** | `@BeforeEach` constructs many unrelated collaborators | Extract focused classes |
| **OCP** | Adding a new variant requires editing an existing class | Extract a Strategy interface |
| **LSP** | A specific implementation is required for the test to pass | Fix the contract; write contract tests |
| **ISP** | Mock or fake must implement methods the subject never calls | Split the interface by caller |
| **DIP** | Test calls `new ConcreteClass()` for a collaborator | Inject via interface through constructor |
