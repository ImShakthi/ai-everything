# Good and Bad Tests

## Static Imports

Every test file should start with:

```java
import static org.assertj.core.api.Assertions.*;
import static org.assertj.core.api.SoftAssertions.assertSoftly;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.BDDMockito.*;
```

---

## Naming: Tests as Specifications

A test name is a specification sentence. It answers: _"What does this system do?"_

**Patterns that work:**

```java
// Given-When-Then as @DisplayName
@DisplayName("given empty cart, when checkout attempted, then order is rejected")

// Behavior statement — noun + verb + condition
@DisplayName("order placed with valid cart has a confirmation number")

// Should style — reads as a requirement
@DisplayName("should reject order when customer credit limit is exceeded")
```

**Anti-patterns:**

```java
// BAD: names a method, not a behavior
@DisplayName("calls paymentService.charge with cart total")

// BAD: meaningless
@DisplayName("test1")
@DisplayName("works correctly")

// BAD: Java method name restated as display name
void testCheckout() { ... }
```

**Rule**: If `@DisplayName` contains a class or method name from production code, the test is testing implementation, not behavior. Rename it.

---

## Arrange-Act-Assert Structure

Every test has exactly three sections, separated by a blank line:

```java
@Test
@DisplayName("confirmed order total reflects all line items")
void confirmedOrderTotalReflectsAllLineItems() {
    // Arrange — build the exact world this test needs
    var widget = new LineItem(Sku.of("WIDGET"), Quantity.of(2), Money.of("10.00"));
    var gadget = new LineItem(Sku.of("GADGET"), Quantity.of(1), Money.of("50.00"));
    var request = new CreateOrderRequest(CUSTOMER_ID, List.of(widget, gadget));

    // Act — single action on the subject under test
    OrderResult result = orderService.place(request);

    // Assert — observable outcome only
    assertThat(result).isInstanceOf(OrderPlaced.class);
    assertThat(((OrderPlaced) result).total()).isEqualTo(Money.of("70.00"));
}
```

---

## Good Tests

**Integration-style**: exercise real code paths through the public API.

```java
// GOOD: tests observable behavior through the public interface
@Test
@DisplayName("user can checkout with a valid cart")
void userCanCheckoutWithAValidCart() {
    // Arrange
    var cart = new Cart();
    cart.add(new CartItem(WIDGET_SKU, Quantity.of(1)));

    // Act
    OrderResult result = checkoutService.process(cart, PAYMENT_METHOD);

    // Assert
    assertThat(result.status()).isEqualTo(OrderStatus.CONFIRMED);
}
```

Characteristics of a good test:

- Tests behavior that a caller or user cares about
- Uses the public API only — no reflection, no package-private access
- Survives internal refactors — renaming a field or extracting a private method does not break it
- Describes WHAT, not HOW
- One logical assertion per test (or one cohesive group in soft assertions)

---

## Bad Tests

**Implementation-detail tests**: coupled to internal structure.

```java
// BAD: verifies internal call, not observable outcome
@Test
void checkoutCallsPaymentServiceCharge() {
    PaymentService mockPayment = mock(PaymentService.class);
    checkoutService.process(cart, mockPayment);
    verify(mockPayment).charge(cart.total(), CUSTOMER_ID); // breaks on any internal refactor
}
```

Red flags:

- Mocking classes *within* the module (not external ports)
- Accessing private state via reflection
- Asserting `verify()` call counts when a return value could be asserted instead
- Test breaks when an internal method is renamed — but user-visible behavior did not change
- `@DisplayName` contains a class or method name from production code

```java
// BAD: bypasses the interface to verify state via the database
@Test
void createUserSavesToDatabase() {
    userService.create(new CreateUserRequest("Alice"));
    Map<String, Object> row = jdbcTemplate.queryForMap(
        "SELECT * FROM users WHERE name = ?", "Alice"
    );
    assertThat(row).isNotNull(); // verifies persistence, not the service contract
}

// GOOD: verifies through the public interface
@Test
@DisplayName("created user is retrievable by id")
void createdUserIsRetrievableById() {
    UserDto created   = userService.create(new CreateUserRequest("Alice"));
    UserDto retrieved = userService.findById(created.id());
    assertThat(retrieved.name()).isEqualTo("Alice");
}
```

---

## JUnit 5 Test Structure

### Class anatomy

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    // External boundaries — mock these
    @Mock private PaymentGateway    paymentGateway;
    @Mock private OrderRepository   orderRepository;

    // Subject under test — construct manually, never @InjectMocks
    private OrderService orderService;

    @BeforeEach
    void setUp() {
        orderService = new OrderService(paymentGateway, orderRepository);
    }

    @AfterEach
    void tearDown() {
        // Only needed for infrastructure that must be explicitly released.
        // Usually empty — Mockito resets mocks automatically between tests.
    }

    @Test
    @DisplayName("order is rejected when requested quantity exceeds stock")
    void orderRejectedWhenQuantityExceedsStock() {
        // Arrange
        var order = new PlaceOrderRequest(CUSTOMER_ID, Sku.of("WIDGET"), Quantity.of(100));
        given(orderRepository.stockFor(Sku.of("WIDGET"))).willReturn(Quantity.of(5));

        // Act
        OrderResult result = orderService.place(order);

        // Assert
        assertThat(result.isFailure()).isTrue();
        assertThat(result.failureReason()).isEqualTo(FailureReason.INSUFFICIENT_STOCK);
    }
}
```

### Grouping with `@Nested` — Given context

Each `@Nested` class represents a **Given** context. Tests inside it share a `@BeforeEach` setup. This keeps individual tests short.

```java
class CartTest {

    private Cart cart;

    @Nested
    @DisplayName("given an empty cart")
    class GivenEmptyCart {

        @BeforeEach
        void setUp() {
            cart = new Cart();
        }

        @Test
        @DisplayName("total is zero")
        void totalIsZero() {
            assertThat(cart.total()).isEqualTo(Money.ZERO);
        }

        @Test
        @DisplayName("checkout throws EmptyCartException")
        void checkoutThrowsEmptyCartException() {
            assertThatThrownBy(() -> checkoutService.process(cart))
                .isInstanceOf(EmptyCartException.class)
                .hasMessageContaining("cart is empty");
        }
    }

    @Nested
    @DisplayName("given a cart with two items")
    class GivenCartWithTwoItems {

        @BeforeEach
        void setUp() {
            cart = new Cart();
            cart.add(new CartItem(WIDGET_SKU, Quantity.of(1)));
            cart.add(new CartItem(GADGET_SKU, Quantity.of(1)));
        }

        @Test
        @DisplayName("total reflects sum of item prices")
        void totalReflectsSumOfItemPrices() {
            assertThat(cart.total())
                .isEqualTo(WIDGET_PRICE.add(GADGET_PRICE));
        }

        @Test
        @DisplayName("item count is two")
        void itemCountIsTwo() {
            assertThat(cart.itemCount()).isEqualTo(2);
        }
    }
}
```

### Parameterized tests — one behavior, many data points

Use `@ParameterizedTest` instead of duplicating test structure.

```java
@ParameterizedTest(name = "code \"{0}\" applies {1}% discount")
@CsvSource({
    "SAVE10,  10",
    "SAVE20,  20",
    "VIP,     30",
    "STUDENT, 15"
})
void discountCodeAppliesCorrectPercentage(String code, int expectedPct) {
    Money basePrice = Money.of("100.00");
    Money discounted = discountService.apply(code, basePrice);
    Money expected   = basePrice.multiplyPercent(100 - expectedPct);
    assertThat(discounted).isEqualTo(expected);
}
```

Use `@MethodSource` when test data requires object construction. Annotate the test class with `@TestInstance(Lifecycle.PER_CLASS)` to allow the source method to be non-static:

```java
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
class OrderValidationTest {

    Stream<Arguments> invalidRequests() {
        return Stream.of(
            Arguments.of(null,                        "request must not be null"),
            Arguments.of(requestWithNoItems(),        "order must have at least one item"),
            Arguments.of(requestWithExpiredPromoCode(),"promo code has expired")
        );
    }

    @ParameterizedTest(name = "{1}")
    @MethodSource("invalidRequests")
    void rejectsInvalidRequest(CreateOrderRequest request, String expectedMessage) {
        assertThatThrownBy(() -> orderService.place(request))
            .isInstanceOf(InvalidOrderException.class)
            .hasMessageContaining(expectedMessage);
    }

    private CreateOrderRequest requestWithNoItems() {
        return new CreateOrderRequest(CUSTOMER_ID, List.of());
    }

    private CreateOrderRequest requestWithExpiredPromoCode() {
        return new CreateOrderRequest(CUSTOMER_ID, List.of(WIDGET_ITEM), PromoCode.of("EXPIRED99"));
    }
}
```

### Exception assertions

```java
// Assert type and message together
@Test
@DisplayName("throws IllegalArgumentException when order id is null")
void throwsWhenOrderIdIsNull() {
    assertThatThrownBy(() -> orderService.findById(null))
        .isInstanceOf(IllegalArgumentException.class)
        .hasMessageContaining("id must not be null");
}

// Type-safe fluent form — more readable for checked exceptions
@Test
@DisplayName("throws PaymentException when card is declined")
void throwsPaymentExceptionWhenCardIsDeclined() {
    given(paymentGateway.charge(any(), any())).willThrow(CardDeclinedException.class);

    assertThatExceptionOfType(PaymentException.class)
        .isThrownBy(() -> orderService.place(validRequest()))
        .withMessageContaining("card declined");
}
```

### Soft assertions — all failures reported before stopping

Use when verifying multiple properties of one result. Without soft assertions, the first failing `assertThat` hides the rest.

```java
@Test
@DisplayName("generated invoice has correct billing details")
void generatedInvoiceHasCorrectBillingDetails() {
    Invoice invoice = invoiceService.generate(ORDER);

    assertSoftly(softly -> {
        softly.assertThat(invoice.total()).isEqualTo(Money.of("99.99"));
        softly.assertThat(invoice.currency()).isEqualTo(Currency.getInstance("USD"));
        softly.assertThat(invoice.lineItems()).hasSize(3);
        softly.assertThat(invoice.issuedAt()).isEqualTo(FIXED_INSTANT);
    });
}
```

### Collection and stream assertions

```java
// Size
assertThat(result.lineItems()).hasSize(2);

// Contains (regardless of order)
assertThat(result.appliedPolicies())
    .containsExactlyInAnyOrder(VIP_POLICY, LOYALTY_POLICY);

// All elements satisfy a condition
assertThat(result.lineItems())
    .allSatisfy(item -> assertThat(item.total()).isGreaterThan(Money.ZERO));

// Extracting a field for comparison
assertThat(result.lineItems())
    .extracting(LineItem::sku)
    .containsExactly(Sku.of("WIDGET"), Sku.of("GADGET"));

// None match
assertThat(result.errors())
    .noneMatch(error -> error.severity() == Severity.CRITICAL);
```

### Optional assertions

```java
// Present with value
assertThat(repository.findById(SAVED_ID))
    .isPresent()
    .get()
    .extracting(Order::status)
    .isEqualTo(OrderStatus.CONFIRMED);

// Empty
assertThat(repository.findById(OrderId.of("UNKNOWN")))
    .isEmpty();
```

### Tagging and timeout

```java
@Tag("integration")        // run with: mvn test -Dgroups=integration
@Tag("slow")
@Test
void persistsOrderToDatabase() { ... }

@Test
@Timeout(value = 200, unit = TimeUnit.MILLISECONDS)   // fails if slower — enforces Fast
void discountCalculationCompletesQuickly() { ... }
```

---

## Test Independence

Each test must be fully independent. Independence is violated when:

- A test writes to a shared mutable field that another test reads
- Tests must run in a specific order to pass
- `@BeforeEach` assumes state left by a previous test

```java
// BAD: shared mutable state accumulates across tests
private static final List<String> events = new ArrayList<>();

// GOOD: fresh instance before each test
private List<String> events;

@BeforeEach
void setUp() {
    events = new ArrayList<>();
}
```

For integration tests with real infrastructure (embedded database, in-memory broker), reset state in `@BeforeEach` or annotate with `@Transactional` to roll back after each test.

---

## Test Data Builders

Avoid constructors with many parameters in test setup. Use static factory methods or builders to make test data readable:

```java
// Static factory in the test class — readable, self-documenting
class OrderServiceTest {

    private static CreateOrderRequest singleItemRequest() {
        return new CreateOrderRequest(
            CustomerId.of("CUST-42"),
            List.of(new LineItem(Sku.of("WIDGET"), Quantity.of(1)))
        );
    }

    private static CreateOrderRequest requestFor(CustomerId customerId, LineItem... items) {
        return new CreateOrderRequest(customerId, List.of(items));
    }

    @Test
    @DisplayName("placed order is associated with the requesting customer")
    void placedOrderIsAssociatedWithRequestingCustomer() {
        var customerId = CustomerId.of("CUST-99");
        var result = orderService.place(requestFor(customerId, WIDGET_LINE_ITEM));
        assertThat(((OrderPlaced) result).customerId()).isEqualTo(customerId);
    }
}
```

Shared fixtures belong as constants or in a dedicated `Fixtures` class, not in `@BeforeEach`, unless every test in the class actually needs them:

```java
final class OrderFixtures {
    static final CustomerId CUSTOMER_ID    = CustomerId.of("CUST-1");
    static final Sku        WIDGET_SKU     = Sku.of("WIDGET");
    static final Money      WIDGET_PRICE   = Money.of("9.99");
    static final LineItem   WIDGET_ITEM    = new LineItem(WIDGET_SKU, Quantity.of(1));

    private OrderFixtures() {}
}
```

---

## Java 21 Idioms in Tests

### Records for test value objects

Records are ideal for test-only value types — immutable, `equals`/`hashCode`/`toString` for free:

```java
record ExpectedInvoice(Money total, int lineItemCount, Currency currency) {

    static ExpectedInvoice standard() {
        return new ExpectedInvoice(
            Money.of("99.99"),
            3,
            Currency.getInstance("USD")
        );
    }
}

@Test
@DisplayName("generated invoice matches expected billing details")
void generatedInvoiceMatchesExpectedBillingDetails() {
    Invoice invoice  = invoiceService.generate(ORDER);
    ExpectedInvoice expected = ExpectedInvoice.standard();

    assertThat(invoice.total()).isEqualTo(expected.total());
    assertThat(invoice.lineItems()).hasSize(expected.lineItemCount());
    assertThat(invoice.currency()).isEqualTo(expected.currency());
}
```

### Sealed types — exhaustive assertion helpers

When production code uses sealed types, write switch-based assertion helpers that the compiler keeps exhaustive:

```java
// Production sealed type
sealed interface OrderResult permits OrderPlaced, OrderFailed {}
record OrderPlaced(String confirmationId, CustomerId customerId, Money total) implements OrderResult {}
record OrderFailed(FailureReason reason, String message)                      implements OrderResult {}

// In test — helper that never silently misses a new subtype
private static OrderPlaced assertPlaced(OrderResult result) {
    return switch (result) {
        case OrderPlaced placed -> placed;
        case OrderFailed failed -> throw new AssertionError(
            "Expected OrderPlaced but got OrderFailed: " + failed.reason()
        );
    };
}

@Test
@DisplayName("placed order has a non-blank confirmation id")
void placedOrderHasNonBlankConfirmationId() {
    OrderResult result = orderService.place(validRequest());
    OrderPlaced placed = assertPlaced(result);
    assertThat(placed.confirmationId()).isNotBlank();
}
```

### Pattern matching for type assertions

```java
// Type assertion with safe cast using pattern matching
@Test
@DisplayName("failed order reports INSUFFICIENT_STOCK reason")
void failedOrderReportsInsufficientStockReason() {
    given(inventoryService.stockFor(any())).willReturn(Quantity.ZERO);

    OrderResult result = orderService.place(validRequest());

    assertThat(result).isInstanceOf(OrderFailed.class);
    if (result instanceof OrderFailed failed) {
        assertThat(failed.reason()).isEqualTo(FailureReason.INSUFFICIENT_STOCK);
    }
}
```

### Text blocks for multiline expected values

```java
@Test
@DisplayName("serialized order matches expected JSON structure")
void serializedOrderMatchesExpectedJsonStructure() {
    OrderPlaced order = new OrderPlaced("ORD-001", CUSTOMER_ID, Money.of("99.99"));

    String actualJson = serializer.toJson(order);

    String expectedJson = """
            {
              "confirmationId": "ORD-001",
              "total": 99.99,
              "currency": "USD"
            }
            """;
    assertThat(actualJson).isEqualToIgnoringWhitespace(expectedJson);
}
```

### `var` — reduce noise, preserve clarity

Use `var` when the right-hand side makes the type obvious. Avoid it when the type is meaningful context for the reader:

```java
// GOOD: type is obvious from the constructor call
var request = new CreateOrderRequest(CUSTOMER_ID, List.of(WIDGET_ITEM));
var result  = orderService.place(request);

// AVOID: OrderResult is meaningful — explicit type helps the reader
OrderResult result = orderService.place(request);

// GOOD: type is clear from the generic method
var orders = repository.findByCustomer(CUSTOMER_ID);  // List<Order>
```
