# Development Guidelines

## Build & Test Commands

- Tasks are defined in `Taskfile.yaml` ([Task](https://taskfile.dev)); list them with `task --list`
- Build: `task build` (binary in `.build/bin/`)
- Run tests: `task test` (`task test:race` with the race detector)
- Run specific test: `go test -run TestName ./path/to/package`
- Coverage report: `task test:cover` (HTML report in `.build/coverage/`)
- Run linting: `task lint`
- Format code: `task format`
- Security checks: `task security` (gosec + govulncheck for every release target)
- Full CI / pre-push gate: `task check` (install the pre-push hook with `task hooks:install`)
- Run code generation: `go generate ./...`
- On completion, use formatting (`task format`), code generation (`go generate ./...`), and the full gate (`task check`)
- Never commit without running completion sequence

## Important Workflow Notes

- Always run tests, format, and linter
- For linter use `task lint`
- Run tests, format, and linter after making significant changes to verify functionality
- Go version: 1.27+ (the exact toolchain is pinned by the `go` directive in `go.mod`)
- Don't add "Generated with Claude Code" or "Co-Authored-By: Claude" to commit messages or PRs
- Do not include "Test plan" sections in PR descriptions
- Do not add comments that describe changes, progress, or historical modifications. Avoid comments like "new function," "added test," "now we changed this," or "previously used X, now using Y." Comments should only describe the current state and purpose of the code, not its history or evolution.
- Use `go:generate` for generating mocks, never modify generated files manually. Mocks are generated with `go.uber.org/mock/mockgen`.
- After important functionality added, update README.md accordingly
- Always write unit tests instead of manual testing
- Don't manually test by running servers and using curl - write comprehensive unit tests instead

## Code Style Guidelines

- The codebase follows standard Go conventions. When in doubt, check the [Effective Go](https://golang.org/doc/effective_go) guide.
- Follow [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- Use snake_case for filenames, camelCase for variables, PascalCase for exported names
- Group imports: standard library, then third-party, then local packages
- Error handling: check errors immediately and return them with context
- Use meaningful variable names; avoid single-letter names except in loops
- Validate function parameters at the start before processing
- Return early when possible to avoid deep nesting
- Prefer composition over inheritance
- Interfaces: Define interfaces in consumer packages
- Function size preferences:
  - Aim for functions around 50-60 lines when possible
  - Don't break down functions too small as it can reduce readability
  - Maintain focus on a single responsibility per function
- Comment style: in-function comments should be lowercase sentences
- Code width: keep lines under 120 characters when possible
- Format: Use `task format`
- Use existing structs from lower-level packages directly, don't duplicate them
  - When a struct is already defined in a lower-level package, use it directly instead of creating a duplicate definition
- Never add comments explaining what interface a struct implements - this is client-side concern
  - Don't write comments like "implements the Fetcher interface" - the consumer of the interface decides what implements it, not the provider
- In any file with structs and methods, order should be:
    1. Structs with methods first
    2. Interfaces after
    3. Data structs after

### Error Handling

- Use `fmt.Errorf("context: %w", err)` to wrap errors with context
- Check errors immediately after function calls
- Return detailed error information through wrapping

### Comments

- All comments inside functions should be lowercase
- Document all exported items with proper casing
- Use inline comments for complex logic
- Start comments with the name of the thing being described

### Testing

- Use table-driven tests where appropriate
- Use subtest with `t.Run()` to make test more structured
- Use `require` for fatal assertions, `assert` for non-fatal ones
- Use mock interfaces for dependency injection
- Test names follow pattern: `Test<Type>_<method>`

## Libraries

- CLI commands: `github.com/spf13/cobra`
- GitLab API client: `gitlab.com/gitlab-org/api/client-go`
- Testing: `github.com/stretchr/testify`
- Mock generation: `go.uber.org/mock`
- Terminal UI: `github.com/briandowns/spinner` for loading indicators
- Table formatting: `github.com/jedib0t/go-pretty/v6` for table output
- To access libraries, figure how to use and check their documentation, use `go doc` command and `gh` tool
