# Java standards

*Based on the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html), [Effective Java](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/) (Bloch), and modern Java (21 LTS).*

## Formatting

- **Indentation**: 2 spaces (Google style); braces K&R ("Egyptian"); braces mandatory even for single statements.
- **Line length**: 100 columns.
- **Imports**: no wildcard imports; static imports sparingly, one per line.
- One top-level class per file; member ordering: static → fields → constructors → methods.

## Naming

- `PascalCase` classes, interfaces, records, enums.
- `camelCase` methods, fields, parameters, local variables.
- `UPPER_SNAKE_CASE` constants (`static final`).
- Test classes: `ClassNameTest`; test methods: descriptive snake_case in backticks or `methodName_condition_result`.

## Design (Effective Java core)

- **Immutability first**: `final` fields, records for data carriers, defensive copies of mutable inputs.
- **Fail fast**: validate constructor/method arguments (`Objects.requireNonNull`, range checks); throw early with clear messages.
- **`Optional<T>`** as return type for possibly-absent values; never `Optional` for fields or parameters; never return `null` collections (return empty ones).
- **Prefer composition over inheritance**; design for extension or prohibit it (`final`, sealed types).
- **Minimize accessibility**: make everything `private` by default; expose minimal API.
- **Generic types** over raw types; PECS (Producer-Extends, Consumer-Super).

## Modern Java (21 or 25 LTS)

- Records for immutable data: `record Point(int x, int y) {}`.
- Sealed interfaces + pattern matching for closed domains:

```java
sealed interface Shape permits Circle, Rectangle {}
record Circle(double radius) implements Shape {}
record Rectangle(double w, double h) implements Shape {}

double area(Shape s) {
    return switch (s) {
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Rectangle r -> r.w() * r.h();
    };
}
```

- `var` for local variables when the type is obvious; text blocks for multi-line strings.
- Virtual threads (Project Loom, `Thread.ofVirtual()`) for I/O-bound workloads.

## Error Handling

- Checked vs unchecked: unchecked (`RuntimeException`) for programming errors / invalid state; checked for recoverable conditions — but prefer `Optional`/result validation over exceptions for expected cases.
- Never swallow exceptions; catch the narrowest type; preserve cause with `new SomeException("msg", cause)`.
- Standard exceptions: `IllegalArgumentException`, `IllegalStateException`, `UnsupportedOperationException`, `NoSuchElementException`.

## Tooling

- **Build**: Maven or Gradle (Gradle Kotlin DSL recommended for new projects).
- **Formatter**: google-java-format via [Spotless](https://github.com/diffplug/spotless) plugin.
- **Lint/Analysis**: Checkstyle (Google config), Error Prone, SpotBugs.
- **Testing**: JUnit 5, Mockito, [AssertJ](https://github.com/assertj/assertj) for fluent assertions; Testcontainers for integration tests.
- **Docs**: Javadoc; nullability via annotations or JSpecify.