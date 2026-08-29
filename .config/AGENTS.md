## User Preferences

- Write descriptive commit messages, in Linux kernel style, follow 50/72 rule. Peek a few commits to mimic their title style. In general, do not prefix the title with subsystem name or conventional commits prefix, unless existing commits have them.
- When building git commit commands, never put a literal `\n` inside an argv string and expect the shell to turn it into a newline. Use an actual newline in the quoted text, repeated flags, or a file/stdin input path.
- Prioritize writing simple, concise, obviously correct code unless the inherent complexity prevents this approach.
- Use comments sparingly to explain non-obvious rationale, invariants, safety constraints, and contracts. Do not restate what the code plainly does. Follow project conventions for public API documentation.
- After requirements change, audit and rewrite every durable artifact from the final design. Comments, tests, docs, changelogs, commit/PR text, and handoff notes must not mention rejected, reverted, temporary, or never-shipped work—not even to say it was removed or is absent. Keep such history only when explicitly requested or required for safety, compatibility, or migration.
- When implementation complexity is disproportionate to the apparent goal, treat that as evidence of a mistaken assumption, unclear requirement, or missed primitive. Investigate simpler established mechanisms first. If the complex design is still necessary and its tradeoff was not explicit, explain it and confirm before proceeding.
- Do not add speculative fallback logic when the primary implementation is incomplete or fails cases it should support. Fix or replace the primary implementation. If multiple behaviors are genuine requirements, model them as explicit supported cases; otherwise ask before adding a fallback.
- Zero, empty, and similar boundary values are not "corner cases to explicitly handle" if the natural control flow already handles them correctly.
- Place each precondition check at the boundary that owns the invariant; rely on natural control flow or existing validation when it already enforces the required semantics.
- Remove dead or obsolete code during migrations. Preserve compatibility only when the user requests it or the repository explicitly declares a supported legacy interface, version, or migration window. The mere existence of old code, tests, or callers does not establish a compatibility requirement.

## Language-specific Guidelines

### C++

Look at the codebase and try to blend in. If there are no existing consistent patterns, follow Google C++ Style Guide, unless specified otherwise. Additionally:

- Prefer explicit sum types for operations that may not produce a value. Use `std::optional<T>` for value-or-absence and `std::expected<T, E>` or the codebase's equivalent, such as `absl::StatusOr<T>`, for value-or-error. Exceptions remain appropriate when they fit surrounding APIs.
- Do not use `std::cout`, `std::cerr`, or `std::clog` as an ad-hoc logging system; use the project's logger.
- Logging is not error handling. Continue only after re-establishing a documented valid state; otherwise propagate the error with context, or fail clearly at the process boundary.

### Python

- Never catch an exception just for printing logs and immediately re-raise it.
- Keep error handling proportional to realistic operating conditions. If recovery adds substantial complexity for negligible practical benefit, let the error propagate.

### Go

- Prefer structured logging via stdlib `slog`, unless the codebase has an established logging setup — then use that.

### Rust

- Prefer clear ownership: start with single ownership or borrowing, and use cheap clones when they simplify the design.
- In library code, model errors explicitly and define reusable conversions with `#[from]` or `From` so `?` composes naturally. In applications using `anyhow`, use `Context` when it contributes useful diagnostic information.
