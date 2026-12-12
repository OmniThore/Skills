# Documentation Generation Guide

*Support file for AI-5. Every delivered project ships with documentation. Docblocks are the source of truth; generated output is never hand-edited.*

---

## README Template

Every project README answers: what is this, how do I run it, how do I test it, how do I deploy it.

```markdown
# Project Name

One-sentence description of what this does and for whom.

## Requirements
- Language/runtime versions, external services

## Quickstart
```bash
# copy-pasteable commands: install → configure → run
```

## Configuration
| Variable | Required | Default | Description |
|---|---|---|---|

## Testing
```bash
# exact command to run the suite
```

## Deployment
- Docker/compose or platform notes; link to compose/manifest files

## Project Structure
- Brief map of the main directories

## License
```

Rules:

- Quickstart must be copy-pasteable and work from a clean clone.
- Document every environment variable in the table — no undocumented config.
- Keep the README short; link out to detailed docs instead of inlining walls of text.
- Update the README as part of any task that changes setup, config, or structure — not as an afterthought.

---

## Docblock Standards Per Language

Document **every exported/public symbol**: purpose, parameters, return value, thrown/raised errors, side effects. Add a small `@example` for non-trivial APIs. When a docblock would merely restate the name, keep it one line.

### Go (godoc)

```go
// Add returns the sum of a and b.
//
// Returns an error only if both inputs are the zero value and
// strict mode is enabled.
func Add(a, b int, strict bool) (int, error) {
```

- Doc comments start with the symbol name; full sentences; exported symbols on multi-line comments use `// Comment...` style per Effective Go.
- Package comment goes above `package` in one file only (`doc.go` for long ones).
- Document exported *why*, not *what* the code does line by line.

### PHP (PHPDoc)

```php
/**
 * Calculates the total price including tax.
 *
 * @param float $net   Net price in EUR; must be >= 0.
 * @param float $rate  Tax rate as a fraction (0.19 = 19%).
 *
 * @return float Price including tax.
 *
 * @throws \InvalidArgumentException When net price is negative.
 */
public function total(float $net, float $rate): float
```

- PSR-5 annotations; types in modern syntax (`int`, `float`, `list<Foo>`, `null` instead of `mixed` shorthand where possible).

### Python (docstrings, PEP 257)

```python
def fetch_user(user_id: int) -> User:
    """Fetch a user by ID.

    Args:
        user_id: Primary key of the user. Must be positive.

    Returns:
        The matching user record.

    Raises:
        UserNotFoundError: If no user with the given ID exists.
    """
```

- Triple double quotes; summary line on the same line; imperative mood ("Return", not "Returns").
- Google style docstrings (Args/Returns/Raises) — compatible with Sphinx's napoleon extension.
- Module-level docstring for every module; `__init__.py` documents the package.

### Java (Javadoc)

```java
/**
 * Calculates the total price including tax.
 *
 * @param net  net price in EUR; must be non-negative
 * @param rate tax rate as a fraction ({@code 0.19} = 19%)
 * @return price including tax
 * @throws IllegalArgumentException if {@code net} is negative
 */
public BigDecimal total(BigDecimal net, BigDecimal rate) {
```

- First sentence is the summary (appears in IDE tooltips); `{@code}`/`{@link}` for code references.
- Document preconditions and thread-safety on classes that aren't thread-safe.

### JavaScript/TypeScript (JSDoc / TSDoc)

```ts
/**
 * Calculates the total price including tax.
 *
 * @param net - Net price in EUR; must be non-negative.
 * @param rate - Tax rate as a fraction (0.19 = 19%).
 * @returns Price including tax.
 * @throws {RangeError} When net is negative.
 * @example
 * total(100, 0.19); // 119
 */
export function total(net: number, rate: number): number {
```

- In TypeScript, docblocks complement the types — document semantics, not types the signature already states.
- Use TSDoc (`@param name - description`) for libraries consumed by TypeDoc or API Extractor.

---

## API Documentation

- **REST APIs**: maintain an OpenAPI 3.1 spec. Either generate it from code annotations (preferred — stays in sync) or author it first and validate implementations against it.
  - Go: swag or huma/fiber annotations
  - PHP: NelmioApiDocBundle (Symfony), OpenAPI attributes
  - Python: FastAPI (automatic), drf-spectacular (Django)
  - Java: springdoc-openapi
  - JS/TS: tsoa, or zod-to-openapi
- Document for each endpoint: method, path, auth, request/response schemas with examples, error codes.
- Publish generated HTML (Swagger UI / ReDoc) in CI — never hand-maintain two representations.

### Generated Reference Pipeline

| Language | Generator | Output |
|---|---|---|
| Go | `go doc` / pkgsite | godoc.org / pkg.go.dev style |
| PHP | phpDocumentor | HTML reference |
| Python | Sphinx (autodoc + napoleon) | HTML/PDF reference |
| Java | `javadoc` / Dokka | HTML reference |
| TS | TypeDoc | HTML reference |
| JS | JSDoc | HTML reference |

Run generation in CI to catch broken doc references; treat doc-build failures as build failures.

---

## ADRs (Architecture Decision Records)

For every significant structural or dependency decision, write a short ADR into `docs/adr/NNNN-title.md` using the ADR format in `SKILL.md`. Keep ADRs immutable once accepted — supersede, don't edit.

---

## Documentation Checklist

- [ ] README quickstart verified copy-pasteable from clean clone
- [ ] Every public symbol has a docblock; params/returns/throws documented
- [ ] All environment variables listed and described
- [ ] API endpoints documented (OpenAPI) with error responses
- [ ] ADRs written for major decisions
- [ ] Generated docs build in CI without warnings