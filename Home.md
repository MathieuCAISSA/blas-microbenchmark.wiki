**blas-microbenchmark** measures and compares BLAS libraries: one program per routine, every result checked against a reference before it is timed, and a one-page HTML report.

This wiki holds what the documentation does not: results measured on real machines, and answers to the questions that come up. The documentation itself is elsewhere, and is the reference:

| What | Where |
|---|---|
| Installing, a first run | the [README](https://github.com/MathieuCAISSA/blas-microbenchmark#readme) |
| Every option, how a number is measured, the output formats | the manual, [`blas-microbenchmark(1)`](https://mathieucaissa.github.io/blas-microbenchmark/blas-microbenchmark.html), also `man blas-microbenchmark` |
| The report | [`bmb_report(1)`](https://mathieucaissa.github.io/blas-microbenchmark/bmb_report.html) |
| What a run and a report look like | [Outputs](https://mathieucaissa.github.io/blas-microbenchmark/outputs.html) |
| Building from git, the tests, CI, releases | [AGENTS.md](https://github.com/MathieuCAISSA/blas-microbenchmark/blob/main/AGENTS.md) and [doc/dev/](https://github.com/MathieuCAISSA/blas-microbenchmark/tree/main/doc/dev) |
| What changed | [CHANGELOG.md](https://github.com/MathieuCAISSA/blas-microbenchmark/blob/main/CHANGELOG.md) and the [releases](https://github.com/MathieuCAISSA/blas-microbenchmark/releases) |
| Bugs, ideas | the [issues](https://github.com/MathieuCAISSA/blas-microbenchmark/issues); what is planned, the [roadmap](https://github.com/users/MathieuCAISSA/projects/1) |

## In this wiki

- **[[Results]]**: measurements on real machines, with the commands, the libraries, the result files and the report, so that anyone can compare with their own.
- **[[FAQ]]**: `configure` not finding a BLAS, a wrong result, warnings, counters, the report refusing a file.
