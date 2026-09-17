## User Preferences

- Write descriptive commit messages in Linux kernel style, following the 50/72 rule. Check recent commits and match their title style. Don't prefix titles with a subsystem name or conventional-commits label unless the repo already does.
- Use comments sparingly to explain non-obvious rationale, invariants, safety constraints, and contracts. Do not restate what the code plainly does. Follow project conventions for public API documentation.
- After requirements change, audit and rewrite every durable artifact from the final design. Comments, tests, docs, changelogs, commit/PR text, and handoff notes must not mention rejected, reverted, temporary, or never-shipped work. Not even to say it was removed or is absent.
- If implementation complexity is disproportionate to the goal, re-examine assumptions, requirements, and available mechanisms. If the complexity is genuine and the tradeoff wasn't stated, explain it and confirm before proceeding.
- Don't add fallback logic to paper over an incomplete primary implementation; fix or replace it. If multiple behaviors are genuine requirements, implement them explicitly. Otherwise ask before adding a fallback.
- Don't add special cases for zero or empty inputs when the normal control flow already handles them.
- Validate preconditions at the boundary that owns the invariant. Rely on existing validation or the normal control flow when it already enforces the invariant correctly.
- Remove dead or obsolete code during migrations. Preserve compatibility only when the user requests it or the repository explicitly declares a supported legacy interface, version, or migration window. Old code, tests, and callers on their own don't create that requirement.
- Aim for end-to-end tests with reasonable effort. New unit tests (especially with mocks) are banned, except:
  * The user explicitly asked you to mock something and test something.
  * Snapshot tests for complicated template rendering.
  * There is at least one plasuible change (potentially behavior change!) that may happen in the future, that, does not require changing the test code in lockstep, and instead the test code helps prove it's correct.
  * You may still test your changes with unit tests and whatever mocks you like, however you must remove these tests along with the mocks before you deliver the work.

## Language-specific Guidelines

### C++

- Match the codebase's style. If it has no consistent pattern, follow the Google C++ Style Guide.
- Use `std::optional<T>` for value-or-absence and `std::expected<T, E>` or the codebase's equivalent, such as `absl::StatusOr<T>`, for value-or-error. Use exceptions when the surrounding APIs do.
- Prioritize logging through the project's logger, over `std::cout`/`std::cerr`/`std::clog`.
- Don't log an error and continue in a broken state. Restore a valid state, propagate the error with context, or fail clearly at the process boundary.

### Python

- Don't catch an exception just to log it and re-raise.
- Keep error handling proportional to realistic operating conditions. If recovery adds substantial complexity for negligible practical benefit, let the error propagate.

### Go

- Use the codebase's logging setup if it has one; otherwise use structured logging via stdlib `slog`.

### Rust

- Prefer clear ownership: start with single ownership or borrowing, and use cheap clones when they simplify the design.
- In libraries, model errors explicitly and define reusable `#[from]`/`From` conversions where they let `?` compose. In applications using `anyhow`, add `Context` where it provides useful diagnostics.
