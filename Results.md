Measurements on real machines: each page gives the machine, the libraries and how they were built, the exact commands, what the report shows, and the result files themselves, so that anyone can compare with their own (`bmb_report` takes theirs and these together).

| Machine | Libraries | Version | Date |
|---|---|---|---|
| [[Intel Core Ultra 7 155U, WSL2\|Results-Intel-Core-Ultra-7-155U]] | OpenBLAS 0.3.26, BLIS 0.9.0 | 1.4.0 | 2026-10-09 |

## Adding a machine

Measure with a released version, each command several times into its own file (four runs let the report test the noise), on a machine otherwise idle. Then:

- with write access to the repository, add a page here as the one above is made: the machine (`--version` and the `# ` lines of a run give it), the libraries and how they were built, the commands, a few charts (`doc/screenshots.sh` in the repository makes them), and the files;
- otherwise, open an [issue](https://github.com/MathieuCAISSA/blas-microbenchmark/issues/new/choose) with the result files and the report attached, and the page will be made from them.

Leave out what the results deliberately do not record: hostnames, user names, paths.
