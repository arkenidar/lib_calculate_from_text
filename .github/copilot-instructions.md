# AI Coding Agent Instructions for This Repo

This workspace currently contains a single C++-related item, `calculator.cpp`.
Use these guidelines to stay consistent and useful when editing or expanding it.

## Project Scope
- **Single-purpose utility**: Treat `calculator.cpp` as a small, self-contained calculator program (CLI or library-style) rather than a large application.
- **Incremental changes**: Prefer small, focused edits over large refactors unless the user explicitly requests a redesign.

## C++ Style and Structure
- **Language level**: Default to **modern C++ (C++17 or later)** and use the standard library where possible instead of custom utilities.
- **Headers vs implementation**: If the file currently mixes declarations and definitions, keep changes within `calculator.cpp` unless the user asks to split into headers.
- **I/O model**: If `main` uses `std::cin`/`std::cout`, preserve that pattern for new interactions (avoid introducing other I/O frameworks without request).
- **Error handling**: Follow existing patterns in `calculator.cpp` (e.g., returning error codes vs exceptions). Do not introduce exceptions if the file currently avoids them, and vice versa.

## Build and Run
- Assume the user compiles with a standard C++ compiler (e.g., `g++`). When suggesting commands, use this pattern:
  - `g++ -std=c++17 -Wall -Wextra -O2 calculator.cpp -o calculator`
  - `./calculator`
- If you add additional source files, update commands accordingly (e.g., list all `.cpp` files explicitly).

## Extending the Calculator
- **New operations**: When adding operations (e.g., power, modulo), follow the existing dispatch pattern in `calculator.cpp` (such as `switch` on an operator character or menu choice).
- **Input validation**: Match existing behavior (e.g., whether invalid input exits, reprompts, or prints an error). Do not silently change semantics.
- **Numeric types**: Use the same numeric type as the existing code (e.g., `int`, `double`) for new operations unless the user asks for broader support.

## Tests and Examples
- If you create example usage or basic tests, keep them minimal and CLI-oriented (document simple example invocations in comments or a short `README.md`).
- Do not introduce external testing frameworks unless explicitly requested; rely on simple main-based checks or shell examples.

## Working With the User
- Before major structural changes (splitting files, adding classes, changing I/O model), briefly explain the trade-offs and ask for confirmation.
- When the user asks for new features, keep the CLI interface and behavior consistent unless they specify a different interaction model (GUI, API, etc.).
- When in doubt about desired behavior (e.g., operator precedence, integer division semantics), ask the user or keep behavior aligned with the current implementation.
