# Repository conventions

## 1. What belongs here?

- Your own completed C++ solutions.
- Short notes explaining solutions you completed.
- Contest records for problems you solved during a contest or through upsolving.

Do not add unsolved problems, copied problem banks, or pending-problem lists.

## 2. File naming

Prefer lowercase kebab-case and include the platform problem ID when available:

- `two-sum-1640.cpp`
- `three-indices-1380a.cpp`
- `round-1900-a.cpp`

Avoid generic names such as `main.cpp`, `solution2.cpp`, or `new.cpp`.

## 3. Where should a solution go?

Choose the primary technique used by the solution. If a problem uses several topics, place it in the folder that best represents the central idea. Do not duplicate the same source file across folders.

## 4. Source code

- Use clear variable names where they do not conflict with contest conventions.
- Keep the final submitted solution, not unrelated experiments.
- Remove debug output and unused code.
- Keep a companion Markdown explanation optional, but use it for non-obvious reasoning.

## 5. Contest records

Use one directory per contest under `contests/codeforces/` or `contests/icpc/`. Separate in-contest solves from later upsolves in the contest README.

## 6. Accuracy

Never claim an Accepted verdict, rating, rank, or contest result unless it is verified.
