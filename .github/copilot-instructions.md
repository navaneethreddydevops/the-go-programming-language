# The Go Programming Language - Copilot Instructions

## Project Purpose
This repository serves as a learning and reference implementation for Go programming concepts, likely based on "The Go Programming Language" book (Donovan & Kernighan) or similar Go educational material.

## Codebase Structure
- **Root level**: Go module files and top-level examples
- **Packages**: Organized by chapter or topic, following Go conventions (one concept per package)
- **Test files**: Adjacent to implementation files as `*_test.go`

## Go-Specific Conventions

### Project Setup
- Uses Go modules for dependency management (`go.mod`, `go.sum`)
- Test coverage artifacts excluded in `.gitignore` (`*.out`, `*.coverprofile`)
- Binaries and build outputs ignored (`.exe`, `.dylib`, `.so`)

### Development Workflows
```bash
# Build and test
go build ./...
go test ./...
go test -cover ./...  # With coverage
go test -race ./...   # Race condition detection

# Run specific example
go run ./path/to/package
```

### Code Organization
- **Packages as learning units**: Each package should isolate one concept or chapter topic
- **Example functions**: Use `func main()` for runnable examples, exported functions for reusable patterns
- **Test-driven examples**: Pair implementation with `_test.go` files showing usage patterns

### Testing Patterns
- Use Go's standard `testing` package (no external frameworks required)
- Table-driven tests for multiple cases: define test cases as slice of structs with inputs/expected outputs
- Name test functions as `TestXxx` following Go conventions
- Tests serve dual purpose: validation and documentation of expected behavior

### Common Patterns to Implement
- Interface-based design for abstraction and testability
- Error handling using explicit `error` type (not exceptions)
- Goroutines and channels for concurrency examples
- Defer statements for resource cleanup
- Type assertions and type switches when working with interfaces

## Developer Experience Priorities
1. **Clarity over brevity**: Code should demonstrate concepts clearly
2. **Self-documenting**: Function/variable names explain purpose
3. **Progressive complexity**: Earlier examples simpler than later ones
4. **Go idioms**: Follow idiomatic Go patterns from `Effective Go`

## Key Files to Reference
- `.gitignore`: Standard Go project exclusions
- Repository is foundational; align new files with Go module conventions as content expands
