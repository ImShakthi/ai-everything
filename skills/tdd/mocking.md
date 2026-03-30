# Mocking Guidelines

**Dependency**: `mockito-junit-jupiter` (Mockito 5+, includes the JUnit 5 extension).

```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>5.x.x</version>
    <scope>test</scope>
</dependency>
```

Static imports in every test that uses mocking:

```java
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.BDDMockito.*;
import static org.mockito.Mockito.*;
```

---

## Alignment with TDD Philosophy

Mocking choices flow directly from [SKILL.md](SKILL.md):

**Chicago school (default)** — Assert on state and return values. Use real objects inside the module. Fake or stub only at external boundaries (DB, HTTP, Clock). Tests fail when state is wrong, not when a method wasn't called.

**London school** — Assert on interactions (`verify`). Apply only at true external boundaries where the *call itself* is the observable behavior (email dispatched, event published, audit entry written).

**F.I.R.S.T. connection** — Mocking boundaries keeps tests **Fast** (no network/disk I/O) and **Repeatable** (no external state). Never use mocks to paper over bad design — fix the design.

**DIP connection** — Only mock interfaces (ports) you own. If you need to mock a concrete framework class or a third-party SDK class, wrap it behind your own interface first, then mock the interface.

---

## Test Doubles Taxonomy

Know which double to reach for before reaching for Mockito:

| Type | What it does | When to use |
|---|---|---|
| **Dummy** | Passed but never used | Satisfying a parameter that is irrelevant to this test |
| **Stub** | Returns pre-configured values | Dependency needs to return specific data to exercise the path |
| **Fake** | Simplified but working implementation | Multiple tests need realistic read-after-write behaviour |
| **Spy** | Real object with recording or selective overrides | You own the class but need to verify one side-effect |
| **Mock** | Pre-programmed with expectations | External boundary where the *call itself* is the observable outcome |

**Default choice order**: Fake → Stub → Mock with `verify()`. Reach for `verify()` last.

---

## Setup

```java
@ExtendWith(MockitoExtension.class)   // enables @Mock, @Spy, @Captor; enforces STRICT_STUBS
class OrderServiceTest {

    @Mock private PaymentGateway  paymentGateway;   // port — external boundary
    @Mock private OrderRepository orderRepository;  // port — external boundary

    private OrderService orderService;              // subject under test

    @BeforeEach
    void setUp() {
        // Construct manually — never use @InjectMocks.
        // @InjectMocks silently falls back from constructor injection → setter injection
        // → field injection. When constructor injection fails it hides a DIP violation
        // instead of surfacing it as a compile error.
        orderService = new OrderService(paymentGateway, orderRepository);
    }
}
```

**Why avoid `@InjectMocks`**: it uses reflection and tries three strategies in sequence. If the constructor doesn't match exactly, it injects via fields — bypassing the explicit contract that constructor injection provides.

---

## When to Mock

### Mock these (external boundaries only)

- Repositories / data stores
- HTTP clients, REST or gRPC channels
- Message brokers, event buses, queues
- Email / SMS / push notification senders
- `Clock`, `IdGenerator`, `Random`
- File system, environment variables, third-party SDKs

### Never mock these

- Domain objects, value objects, Java records
- Pure calculation or transformation classes
- Classes within the same bounded context that you own
- Java standard library types (`List`, `Optional`, `Map`, `String`)

If you are mocking a class you own that is not a port, **the design needs to change**. See [interface-design.md](interface-design.md). More mocks on internal classes = more coupling revealed.

Also: **never call `Mockito.reset(mock)`** inside a test. If you need to reset a mock, the test is doing too much — split it into two tests.

---

## Stubbing Return Values

### Basic stubbing — `given / willReturn` (BDDMockito)

Use `BDDMockito` throughout for consistent Given-When-Then language:

```java
@Test
@DisplayName("placed order carries the id assigned by the repository")
void placedOrderCarriesIdAssignedByRepository() {
    // Arrange (Given)
    var order     = new Order(CUSTOMER_ID, List.of(WIDGET_ITEM));
    var savedOrder = order.withId(OrderId.of("ORD-001"));

    given(paymentGateway.charge(order.total(), CUSTOMER_ID))
        .willReturn(PaymentResult.success("PAY-XYZ"));
    given(orderRepository.save(order))
        .willReturn(savedOrder);

    // Act (When)
    OrderResult result = orderService.place(order);

    // Assert (Then) — state, not interaction
    assertThat(result).isInstanceOf(OrderPlaced.class);
    assertThat(((OrderPlaced) result).id()).isEqualTo(OrderId.of("ORD-001"));
}
```

### Dynamic stubbing — `willAnswer`

Use when the return value must be computed from the argument at call time:

```java
given(orderRepository.save(any(Order.class))).willAnswer(invocation -> {
    Order incoming = invocation.getArgument(0);
    return incoming.withId(OrderId.of("ORD-" + System.nanoTime()));
});
```

### Consecutive calls — `willReturn(first, second, ...)`

```java
// First call returns unavailable; second call returns available
given(inventoryService.checkStock(SKU_WIDGET))
    .willReturn(Quantity.ZERO)
    .willReturn(Quantity.of(50));
```

### Stubbing void methods

`given()` cannot stub `void` — use the `will...` forms:

```java
// Throw from a void method
willThrow(new AuditException("disk full"))
    .given(auditLog).record(any(OrderPlacedEvent.class));

// Explicit no-op (this is the Mockito default, but explicit is clearer)
willDoNothing()
    .given(auditLog).record(any(OrderPlacedEvent.class));

// Capture side-effect from a void method (use sparingly — prefer return values)
willAnswer(invocation -> {
    dispatchedEvents.add(invocation.<OrderPlacedEvent>getArgument(0));
    return null;
}).given(eventBus).publish(any(OrderPlacedEvent.class));
```

### Stubbing exceptions on non-void methods

```java
given(paymentGateway.charge(any(), any()))
    .willThrow(new CardDeclinedException("insufficient funds"));
```

Always test the *outcome* the caller sees, not the exception mechanism:

```java
@Test
@DisplayName("returns CARD_DECLINED failure when card is declined")
void returnsCardDeclinedFailureWhenCardIsDeclined() {
    given(paymentGateway.charge(any(), any()))
        .willThrow(new CardDeclinedException("insufficient funds"));

    OrderResult result = orderService.place(validRequest());

    assertThat(result).isInstanceOf(OrderFailed.class);
    assertThat(((OrderFailed) result).reason()).isEqualTo(FailureReason.CARD_DECLINED);
}
```

---

## Argument Matchers

Be as specific as possible. Use matchers only when the exact value genuinely does not matter for this test.

### Common matchers (`org.mockito.ArgumentMatchers`)

```java
any()                          // any object, including null
any(OrderId.class)             // any non-null instance of OrderId
anyString()                    // any non-null String
anyInt()                       // any int / Integer
anyLong()                      // any long / Long
eq(OrderId.of("ORD-001"))      // exact equality — use when the value matters
same(specificInstance)         // reference equality (==)
isNull()                       // null
notNull()                      // non-null
argThat(o -> o.total().isPositive())  // custom predicate inline
```

### Mixing literals and matchers

When *any* argument uses a matcher, *all* arguments in that call must also use matchers:

```java
// WRONG: mixing a literal with a matcher — Mockito will throw
given(gateway.charge(Money.of("99.99"), any())).willReturn(PaymentResult.success());

// CORRECT: wrap the literal in eq()
given(gateway.charge(eq(Money.of("99.99")), any())).willReturn(PaymentResult.success());
```

### Custom `ArgumentMatcher`

When no built-in matcher expresses the intent clearly, implement one. Always override `toString()` for readable failure messages:

```java
class AnOrderForCustomer implements ArgumentMatcher<Order> {
    private final CustomerId customerId;

    AnOrderForCustomer(CustomerId customerId) { this.customerId = customerId; }

    @Override
    public boolean matches(Order order) {
        return order != null && customerId.equals(order.customerId());
    }

    @Override
    public String toString() {
        return "an Order for customer " + customerId;
    }
}

// In test
then(orderRepository).should().save(argThat(new AnOrderForCustomer(CUSTOMER_ID)));
```

---

## Verifying Interactions

Verify only when **the call itself is the observable behavior** — a notification dispatched, an event published, an audit entry written. If you can assert on a return value instead, always do that.

```java
// GOOD: no return value exists — the side-effect is the behavior under test
@Test
@DisplayName("dispatches order-placed event after successful placement")
void dispatchesOrderPlacedEventAfterSuccessfulPlacement() {
    given(orderRepository.save(any())).willReturn(SAVED_ORDER);

    orderService.place(validRequest());

    then(eventPublisher).should().publish(new OrderPlacedEvent(SAVED_ORDER.id()));
    then(eventPublisher).shouldHaveNoMoreInteractions();
}

// BAD: a return value exists — assert on it instead
then(discountCalculator).should().calculate(cart);   // tests HOW, not WHAT
// GOOD:
assertThat(result.total()).isEqualTo(Money.of("90.00"));
```

### Verify variants

```java
// BDDMockito style (consistent with given/willReturn)
then(emailSender).should().send(any());                         // exactly once (default)
then(emailSender).should(times(2)).send(any());                 // exactly twice
then(emailSender).should(never()).send(any());                  // never
then(emailSender).shouldHaveNoInteractions();                   // nothing called at all
then(emailSender).shouldHaveNoMoreInteractions();               // after specific should() calls

// Mockito style (equivalent)
verify(emailSender).send(any());
verify(emailSender, times(2)).send(any());
verify(emailSender, never()).send(any());
verifyNoInteractions(auditLog);
verifyNoMoreInteractions(paymentGateway);
```

### Ordered verification — `InOrder`

Use when the *sequence* of calls is the behavior under test:

```java
@Test
@DisplayName("validates order before charging, charges before persisting")
void validatesBeforeChargingBeforePersisting() {
    given(orderRepository.save(any())).willReturn(SAVED_ORDER);

    orderService.place(validRequest());

    InOrder inOrder = inOrder(orderValidator, paymentGateway, orderRepository);
    inOrder.verify(orderValidator).validate(any());
    inOrder.verify(paymentGateway).charge(any(), any());
    inOrder.verify(orderRepository).save(any());
}
```

---

## Argument Captors

Use `ArgumentCaptor` when you must inspect an argument whose type does not implement meaningful `equals`, making `then(mock).should().method(expectedValue)` impractical.

```java
@Captor
private ArgumentCaptor<EmailMessage> emailCaptor;

@Test
@DisplayName("confirmation email subject includes the order id")
void confirmationEmailSubjectIncludesOrderId() {
    given(orderRepository.save(any())).willReturn(SAVED_ORDER);

    orderService.place(validRequest());

    then(emailSender).should().send(emailCaptor.capture());
    assertThat(emailCaptor.getValue().subject()).contains(SAVED_ORDER.id().value());
    assertThat(emailCaptor.getValue().recipient()).isEqualTo(CUSTOMER_EMAIL);
}
```

**Prefer records or explicit `equals`/`hashCode` over captors.** If `EmailMessage` were a record, the assertion collapses to:
```java
then(emailSender).should().send(new EmailMessage(subject, CUSTOMER_EMAIL, body));
```
A captor is a signal that the domain type needs better value semantics.

---

## Spies — Real Objects with Selective Overrides

Use `@Spy` when you want a real implementation but need to verify one side-effect, or override one method while keeping the rest live.

```java
@Spy
private InMemoryEventBus eventBus = new InMemoryEventBus();

@Test
@DisplayName("publishes OrderPlacedEvent on successful placement")
void publishesOrderPlacedEventOnSuccessfulPlacement() {
    given(orderRepository.save(any())).willReturn(SAVED_ORDER);

    orderService.place(validRequest());

    then(eventBus).should().publish(any(OrderPlacedEvent.class));
}
```

Override a method on a spy while keeping the rest of the object real:

```java
@Spy
private PricingService pricingService = new PricingService(standardPolicy);

// Stub one method — real behavior for all other methods
willReturn(Money.of("0.00")).given(pricingService).calculateTax(any());
```

Note: use `willReturn(...).given(spy).method()` (not `given(spy.method()).willReturn(...)`) for spy stubs — the latter calls the real method before stubbing it.

**Spies are rarely the right choice.** If you need one, ask: should the production class return the event as a value or expose a method the test can assert on directly?

---

## MockedStatic — Static Methods in Legacy Code

Never use static calls to infrastructure in new code — they violate DIP and break Repeatable. For legacy code you cannot refactor yet, use `MockedStatic` inside a try-with-resources block:

```java
@Test
@DisplayName("audit entry timestamp reflects current system time")
void auditEntryTimestampReflectsCurrentSystemTime() {
    LocalDateTime fixedNow = LocalDateTime.of(2026, 1, 15, 10, 0, 0);

    try (MockedStatic<LocalDateTime> mockedTime = mockStatic(LocalDateTime.class)) {
        mockedTime.when(LocalDateTime::now).thenReturn(fixedNow);

        AuditEntry entry = auditService.createEntry("ORDER_PLACED");

        assertThat(entry.timestamp()).isEqualTo(fixedNow);
    }   // static is automatically restored after the try block
}
```

**This is a workaround, not a pattern.** As soon as you own the code, inject `Clock` and remove the static call. See [interface-design.md](interface-design.md) §8.

---

## In-Memory Fakes — Better Than Mocks for Repositories

For repositories exercised across many tests, an in-memory fake is cleaner than repeated stub chains. The fake is a real class — give it its own contract tests.

```java
class InMemoryOrderRepository implements OrderRepository {

    private final Map<OrderId, Order> store    = new LinkedHashMap<>();
    private       long                sequence = 1;

    @Override
    public Order save(Order order) {
        OrderId id    = order.hasId() ? order.id() : OrderId.of("ORD-" + sequence++);
        Order   saved = order.withId(id);
        store.put(saved.id(), saved);
        return saved;
    }

    @Override
    public Optional<Order> findById(OrderId id) {
        return Optional.ofNullable(store.get(id));
    }

    @Override
    public List<Order> findByCustomer(CustomerId customerId) {
        return store.values().stream()
            .filter(o -> o.customerId().equals(customerId))
            .toList();
    }
}
```

Test the fake against the same contract as the real implementation (LSP). Use an abstract contract test class:

```java
abstract class OrderRepositoryContractTest {

    abstract OrderRepository repository();

    @Test
    @DisplayName("saved order is retrievable by its id")
    void savedOrderIsRetrievableById() {
        Order saved = repository().save(new Order(CUSTOMER_ID, List.of(WIDGET_ITEM)));
        assertThat(repository().findById(saved.id())).contains(saved);
    }

    @Test
    @DisplayName("returns empty Optional when id is not found")
    void returnsEmptyWhenIdNotFound() {
        assertThat(repository().findById(OrderId.of("MISSING"))).isEmpty();
    }
}

class InMemoryOrderRepositoryTest extends OrderRepositoryContractTest {
    @Override
    OrderRepository repository() { return new InMemoryOrderRepository(); }
}
```

### Fake vs Mock decision

| Choose **fake** when | Choose **mock / stub** when |
|---|---|
| Multiple tests use the same store | One-off stub for a single test |
| Read-after-write behaviour matters | You need to `verify` the call was made |
| Stub setup is growing repetitive or brittle | A fake would be disproportionately complex |
| The contract has non-trivial semantics to honour | The boundary is trivially simple |

---

## Strict Mocking — The Default

`MockitoExtension` enforces **STRICT_STUBS** by default. This catches:

- Stubs declared but never invoked (dead stubs — usually a renamed method or stale test)
- Invocations that don't match any stub (wrong argument or wrong assumption)

Do not suppress it globally. Apply leniency as narrowly as possible:

```java
// Option 1: lenient per-mock (preferred — only this mock is lenient)
@Mock(lenient = true)
private AuditLog auditLog;

// Option 2: lenient per-stub (narrower than per-mock)
lenient().given(auditLog.record(any())).willReturn(AuditResult.ok());

// Avoid: class-level suppression hides dead stubs everywhere
@MockitoSettings(strictness = Strictness.LENIENT)   // ← avoid
```
