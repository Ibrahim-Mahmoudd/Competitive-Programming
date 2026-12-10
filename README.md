# Competitive Programming

A structured archive of my **solved** competitive programming problems, contest work, and learning progress using **C++**.

> This repository is a record of work I have completed — not a problem bank. Unsolved problems, pending lists, and copied problem statements do not belong here.

## What you will find here

| Area | Purpose |
|---|---|
| [Solutions](solutions/) | Accepted or otherwise completed solutions, organized by topic |
| [Contests](contests/) | My Codeforces and ICPC contest participation and upsolving |
| [Docs](docs/) | Templates and conventions for keeping the repository consistent |

## Repository structure

```text
Competitive-Programming/
├── solutions/
│   ├── complete-search/
│   ├── bit-manipulation/
│   ├── data-structures/
│   ├── sorting/
│   ├── binary-search/
│   ├── two-pointers/
│   ├── greedy/
│   ├── dynamic-programming/
│   ├── graphs/
│   ├── trees/
│   ├── number-theory/
│   ├── strings/
│   ├── mathematics/
│   └── other-topics/
├── contests/
│   ├── codeforces/
│   └── icpc/
├── docs/
│   ├── solution-template.md
│   ├── contest-template.md
│   └── conventions.md
└── README.md
```

## Add a solved problem

1. Solve the problem yourself.
2. Put the source file in the most relevant topic folder.
3. Use a descriptive, filesystem-friendly filename.
4. Add a short companion Markdown note when the reasoning is worth preserving.

Example:

```text
solutions/
└── complete-search/
    ├── three-indices-1380a.cpp
    └── three-indices-1380a.md
```

Use the [solution note template](docs/solution-template.md) when a note is useful. A note is optional; the actual solution file is the essential part.

## Contest workflow

Create one folder per contest inside the appropriate platform folder:

```text
contests/codeforces/
└── round-XXXX/
    ├── README.md
    ├── problem-a.cpp
    └── problem-b.cpp
```

Keep only problems you actually solved during the contest or later upsolving. Use the [contest template](docs/contest-template.md) for the contest summary.

## Quality standards

- Write solutions yourself and keep the code readable.
- Preserve the original problem link and identifier in the companion note when possible.
- Record the key idea, correctness reasoning, complexity, and lessons learned — not a copied editorial.
- Keep contest attempts and later upsolves distinguishable.
- Do not add unsolved problem statements or backlog lists.

## Progress

This repository grows with completed work. Topic folders are categories, **not** a checklist or a claim that a topic has been mastered.
