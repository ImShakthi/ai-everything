---
name: tdd
description: Test-driven development with red-green-refactor loop. Use when user wants to build features or fix bugs using TDD, mentions "red-green-refactor", wants integration tests, or asks for test-first development.
---

# Test-Driven Development

## Stack and Dependencies

```xml
<!-- pom.xml — Maven -->
<dependencies>
    <!-- JUnit 5 -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.11.x</version>
        <scope>test</scope>
    </dependency>
    <!-- AssertJ — fluent assertions -->
    <dependency>
        <groupId>org.assertj</groupId>
        <artifactId>assertj-core</artifactId>
        <version>3.x.x</version>
        <scope>test</scope>
    </dependency>
    <!-- Mockito with JUnit 5 extension -->
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-junit-jupiter</artifactId>
        <version>5.x.x</version>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.x.x</version>
        </plugin>
    </plugins>
</build>
```

Common static imports in every test file:

```java
import static org.assertj.core.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.BDDMockito.*;
import static org.mockito.Mockito.*;
```

---

## The Three Laws of TDD

From Kent Beck / Robert Martin — these are non-negotiable:

1. **Write no production code** unless it is to make a failing test pass.
2. **Write no more of a test** than is sufficient to fail (compilation failure counts as failure).
3. **Write no more production code** than is sufficient to pass the currently failing test.

Violating any law means you are writing validation tests, not design tests. The discipline is the point.

---

## F.I.R.S.T. Principles

Every test must be:

| Principle | Meaning |
|---|---|
| **Fast** | Runs in milliseconds. No real I/O, no `Thread.sleep`, no network. |
| **Independent** | No test depends on another's output or order. Any test can run alone. |
| **Repeatable** | Same result every run, every environment. No system clock, no `Math.random()`. |
| **Self-validating** | Passes or fails — no human inspection of logs required. |
| **Timely** | Written just before the production code. Not after. |

---

## Philosophy

**Core principle**: Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests should not.

**Good tests** are integration-style — they exercise real code paths through public APIs. A good test reads like a specification:
`@DisplayName("order placed with valid cart has a confirmation number")` tells you exactly what capability exists.

**Bad tests** are coupled to implementation. They mock internal collaborators, test private methods, or verify through external means. Warning sign: test breaks when you rename a private method, but no behavior changed.

See [tests.md](tests.md) for concrete examples and [mocking.md](mocking.md) for mocking guidelines.

### London vs Chicago

Two valid schools — know which you are using:

| | Chicago (Classic) | London (Mockist) |
|---|---|---|
| **Assertion style** | Assert on state and return values | Assert on collaborator interactions |
| **Test doubles** | Real objects inside; fakes at boundaries | Mock all collaborators |
| **Design signal** | Painful setup reveals SRP or DIP violation | Mock explosion reveals tight coupling |
| **Best for** | Domain logic, algorithms, pure functions | Application services with side-effect collaborators |

**Default to Chicago** — assert on state, not interactions. Use London-style `verify()` only when the call itself is the observable behavior (email sent, event published). See [mocking.md](mocking.md).

---

## Anti-Pattern: Horizontal Slices

**DO NOT write all tests first, then all implementation.**

This produces bad tests:
- Written against _imagined_ behavior, not _discovered_ behavior
- Test the _shape_ of things (signatures, data structures), not user-facing behavior
- Pass when behavior breaks, fail when behavior is fine

**Correct approach**: Vertical slices via tracer bullets. One test → one implementation → repeat.

```
WRONG (horizontal):
  RED:   test1, test2, test3, test4, test5
  GREEN: impl1, impl2, impl3, impl4, impl5

RIGHT (vertical):
  RED → GREEN: test1 → impl1
  RED → GREEN: test2 → impl2
  RED → GREEN: test3 → impl3
  ...
```

---

## Workflow

### 1. Planning

Before writing any code:

- [ ] Confirm what public interface changes are needed
- [ ] Apply [ISP](interface-design.md) — narrow interfaces defined by callers
- [ ] Identify [deep module](deep-modules.md) opportunities (small interface, deep implementation)
- [ ] List behaviors to test as specification sentences, not implementation steps
- [ ] Get user approval on the plan

Ask: _"What should the public interface look like? Which behaviors are most important to test first?"_

### 2. Tracer Bullet

Write ONE test that proves the end-to-end path works:

```java
// RED: write this first — fails because nothing compiles yet
@Test
@DisplayName("placed order has a confirmation id")
void placedOrderHasAConfirmationId() {
    // Arrange
    var request = new CreateOrderRequest(
        CustomerId.of("CUST-1"),
        List.of(new LineItem(Sku.of("WIDGET"), Quantity.of(1)))
    );

    // Act
    OrderResult result = orderService.place(request);

    // Assert
    assertThat(result).isInstanceOf(OrderPlaced.class);
    assertThat(((OrderPlaced) result).confirmationId()).isNotBlank();
}
// GREEN: write minimum production code to make this pass
```

### 3. Incremental Loop

For each remaining behavior, one at a time:

```
RED:   write next test → it fails
GREEN: minimal code to pass → it passes
```

Rules:
- One failing test at a time — never two red tests simultaneously
- Only enough code to pass the current test
- No speculative code for tests you haven't written yet

### 4. Refactor

After all tests pass — see [refactoring.md](refactoring.md):

- [ ] Extract duplication in production code (DRY applies to production, not tests)
- [ ] Deepen modules — move complexity behind simpler interfaces
- [ ] Apply SOLID where it reduces real coupling, not as ceremony
- [ ] Run tests after each atomic refactor step

**Never refactor while RED.** Get to GREEN first, then clean up.

---

## SOLID in TDD

TDD reveals SOLID violations through test pain. If a test is hard to write, a principle is being violated:

| Pain in test | SOLID violation | Fix |
|---|---|---|
| Constructor needs 5+ mocks | SRP — class does too much | Extract focused collaborators |
| Adding behavior breaks existing tests | OCP — not closed for modification | Introduce Strategy or Decorator |
| Substituting a subtype breaks tests | LSP — subtype violates contract | Fix the contract |
| Mock must implement unused methods | ISP — interface too wide | Split by caller |
| Test constructs `new ConcreteClass()` | DIP — depends on implementation | Inject via interface |

See [interface-design.md](interface-design.md) for the patterns that resolve each.

---

## Checklist Per Cycle

```
[ ] Three Laws followed — no production code without a failing test
[ ] @DisplayName reads as a behavior specification, not a method name
[ ] Arrange-Act-Assert is clearly separated
[ ] Test uses public API only — no reflection, no package-private access
[ ] Test is independent — passes in any order, in isolation
[ ] Test is fast — no real I/O, no Thread.sleep
[ ] Test would survive internal refactor (rename, extract, inline)
[ ] Production code is minimal — no speculative additions
[ ] Assertions use AssertJ (never JUnit assertEquals / assertTrue)
[ ] Mocks only at external boundaries (repository, HTTP client, Clock)
[ ] If test setup was painful, check the SOLID table above
```
