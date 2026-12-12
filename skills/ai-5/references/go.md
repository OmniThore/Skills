# Go standards

*Based on the [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md), [Effective Go](https://go.dev/doc/effective_go) and [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments).*

Concrete patterns (layout, Gin, GORM, table-driven tests): `go-examples.md`.

## Tooling

| Purpose | Tool |
|---|---|
| Format | `gofmt -s -w`, `goimports` |
| Lint | `golangci-lint` |
| Static analysis | `go vet`, `staticcheck` |
| Tests | `testing`, `testify`; run with `-race` |
| Docs | godoc (see `documentation-guide.md`) |

Target the current supported Go release; check go.dev/dl rather than copying a version from an old example.

## Rules

- Run `gofmt -s -w` before commit; tabs; soft line limit 120.
- Errors: wrap with `fmt.Errorf("...: %w", err)`; handle each error once (log or return, not both); don't `panic` outside of truly unrecoverable startup failures.
- Receivers: short and consistent names; pointer receivers when mutating or when the struct is large.
- Interfaces: small, defined at the consumer; verify compliance at compile time:

  ```go
  var _ Store = (*PostgresStore)(nil)
  ```

- Avoid embedding types in public structs (it leaks their API). Make mutexes valid at their zero value; don't use pointers to them.
- Pre-allocate slices/maps when the size is known; prefer `strconv` over `fmt` in hot paths.
- Pass `context.Context` as the first parameter of anything that does I/O or may block.

## Testing

- Table-driven tests with `t.Run` subtests; run with `go test -race ./...`.
- Use `httptest` for handlers; inject dependencies through small interfaces so fakes are trivial.