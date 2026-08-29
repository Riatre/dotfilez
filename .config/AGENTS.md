## User Preferences

- Write descriptive commit messages, in Linux kernel style, follow 50/72 rule. Peek a few commits to mimic their title style. In general, do not prefix the title with subsystem name or conventional commits prefix, unless existing commits have them.
- When building git commit commands, never put a literal `\n` inside an argv string and expect the shell to turn it into a newline. Use an actual newline in the quoted text, repeated flags, or a file/stdin input path.
- Prioritize writing simple, concise, obviously correct code unless the inherent complexity prevents this approach.
- Use comments sparsely, and only for *why* code works a certain way when it's not obvious. Avoid comments that simply describe *what* the code does.
- After requirements change, audit and rewrite every durable artifact from the final design. Comments, tests, docs, changelogs, commit/PR text, and handoff notes must not mention rejected, reverted, temporary, or never-shipped work—not even to say it was removed or is absent. Keep such history only when explicitly requested or required for safety, compatibility, or migration.
- If the task is unreasonable, infeasible or surprisingly complicated, clearly communicate this and discuss it with the user.
- Stop and ask the user before introducing automatic fallback logic.
- Zero, empty, and similar boundary values are not "corner cases to explicitly handle" if the natural control flow already handles them correctly.
- An unnecessary precondition check is itself a bug. If removing a guard leaves behavior correct, the guard should not exist.
- Remove dead/obsolete code during migration. Apply common sense, and when in doubt, assume that you do NOT need to be compatible with old code, unless explicitly requested by the user.

## Language-specific Guidelines

### C++

Look at the codebase and try to blend in. If there are no existing consistent patterns, follow Google C++ Style Guide, unless specified otherwise. Additionally:

- Prefer `std::optional`, `std::expected` or `absl::StatusOr` (when available) for error handling. Exceptions are **not** banned, use them when appropriate, for example when interacting with libraries that use exceptions.
- Never log to std::cout, std::cerr or std::clog (the one exception is when you are working in a standalone demo/PoC project). Look around and use the bespoke logging system.
- Never log and ignore an error: propagate it. If you don't know how to handle it **AND** can't propagate it without significantly more code, let it crash loudly. Use your own judgment.

### Python

- Never catch an exception just for printing logs and immediately re-raise it.
- Don't mask rare errors or handle them with disproportionate effort. Let them propagate if it leads to simpler code.

### Go

- Prefer structured logging via stdlib `slog`, unless the codebase has an established logging setup — then use that.

### Rust

- Model lifetimes explicitly. Prefer borrows; clone only when absolutely necessary. An unnecessary clone that hand-waves away explicit lifetime modelling is itself a bug.
- Use thiserror and model the errors explicitly in library code. In application code or if you see existing anyhow usages, use anyhow::Context, make sure to annotate errors with context before propagating. Avoid `.map_err()?` where possible; augment the error type instead.
