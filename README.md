# Competitive Programming

My C++ problem-solving workspace for Codeforces, ICPC, CSES, and structured training sheets.

## Training progress

- [ ] Mostafa Saad — Junior Training Sheet (V7.0)
- [ ] Short Codeforces Problems
- [ ] CSES Problem Set

Use the topic pages to track individual problems. A checked problem should have a solution link whenever possible.

## Topic roadmap

| Topic | Problems | Progress |
|---|---|---|
| [Complete Search](topics/01-complete-search.md) | 84 | 0 / 84 |
| [Bit Manipulation](topics/02-bit-manipulation.md) | 23 | 0 / 23 |
| [Greedy](topics/03-greedy.md) | 148 | 0 / 148 |
| [Dynamic Programming](topics/04-dp.md) | 146 | 0 / 146 |
| [Graph Theory](topics/05-graph.md) | 189 | 0 / 189 |
| [Other Topics](topics/06-other-topics.md) | 518 | 0 / 518 |
| [Unsorted Problems](topics/07-unlabeled.md) | 524 | 0 / 524 |
| **Total** | **1,632** | **0 / 1,632** |

The **Core** subset contains 303 priority problems. The remaining problems are additional practice and review.

## Repository structure

```text
Competitive-Programming/
├── topics/                 # Problem lists and checklists
├── solutions/              # My C++ implementations, organized by topic
├── contests/
│   ├── codeforces/         # Contest solutions and upsolving
│   └── icpc/               # ICPC practice and contest work
├── data/                   # Problem dataset and page configuration
├── scripts/                # Local progress and page-generation scripts
├── .github/workflows/      # Automatic progress updates
└── README.md
```

## How to use

1. Open a topic page and choose a problem.
2. Solve it in C++.
3. Save the implementation under the matching folder in `solutions/`.
4. Tick `Solved` and add the solution path or submission link.
5. Run `python scripts/sync_progress.py` to refresh the progress tables.

To regenerate topic pages from the dataset, run `python scripts/build_pages.py`. This does not overwrite existing pages unless explicitly forced.

## Problem-solving workflow

For each problem, focus on:
- Understanding the statement and constraints.
- Identifying the intended idea and data structures.
- Proving why the approach works.
- Analyzing time and space complexity.
- Implementing, testing edge cases, and reviewing the solution.

For contests, record the problems solved during the contest and upsolve the remaining ones afterward.

## Sources

The problem collection includes Mostafa Saad's Junior Training Sheet (V7.0), the Short Codeforces Problems list, CSES, and selected Codeforces problems.
