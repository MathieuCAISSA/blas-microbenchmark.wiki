Short answers, each pointing to the section of the manual that has the whole of it. Something missing? Open an [issue](https://github.com/MathieuCAISSA/blas-microbenchmark/issues/new/choose).

## Building

### `configure` does not find my BLAS

Name the library: `--with-blas-backend=openblas|blis|netlib|nvpl|armpl|flexiblas|mkl` (`mkl` from 1.5.0). Then, if it is not in a standard place:

- with a module loaded, `configure` reads the variables it sets (`OPENBLAS_ROOT`, `BLIS_INCDIR`, `ARMPL_LIBDIR`, `MKLROOT`, …);
- otherwise, give the directories: `--with-blas-incpath=DIR` (the one holding `cblas.h`) and `--with-blas-libpath=DIR`.

The error message says which of the two was not found. See the [README](https://github.com/MathieuCAISSA/blas-microbenchmark#install).

### I have two BLAS installed, which one is used?

The one `--version` names (`BLAS backend:` line), with its version string when the library has one: check it. From 1.5.0 on, `--with-blas-incpath`/`--with-blas-libpath` win over a library `configure` finds by itself in the distribution's directories; in 1.4.0 and before, they could lose to it ([#58](https://github.com/MathieuCAISSA/blas-microbenchmark/issues/58)). With Spack, the library of the spec is used, and `spack test run` checks it.

### Can I install it with Spack?

Yes:

```bash
spack repo add https://github.com/MathieuCAISSA/blas-microbenchmark.git
spack install blas-microbenchmark ^openblas
spack load blas-microbenchmark
```

`^blis`, `^netlib-lapack`, `^flexiblas`, `^nvpl-blas`, `^armpl-gcc` and `^intel-oneapi-mkl` (from 1.5.0) work too.

## Running

### Where are the `bmb_*` programs?

Under `libexec/blas-microbenchmark/level1`, `level2` and `level3` of the install prefix, not in `bin`: the [README](https://github.com/MathieuCAISSA/blas-microbenchmark#install) gives the line that puts them on `PATH`, and `spack load` does it for a Spack install.

### The run stopped with "Wrong result"

The library computed a wrong result at that point, and the run stopped with exit status 2 rather than time it; nothing was written to the `-o` file. The message gives the routine, the size, the thread count and the element. See [CHECKING RESULTS](https://mathieucaissa.github.io/blas-microbenchmark/blas-microbenchmark.html#CHECKING_RESULTS) and [EXIT STATUS](https://mathieucaissa.github.io/blas-microbenchmark/blas-microbenchmark.html#EXIT_STATUS). `-C` turns the check off, for a library already checked.

### A warning about the CPU frequency

The CPU frequency governor is not `performance`, or turbo is on: the frequency can change during the run, and so can the numbers. The warning gives the commands that fix it; the run goes on. Virtual machines (WSL included) and containers often expose neither, and then nothing is said. See [OUTPUT](https://mathieucaissa.github.io/blas-microbenchmark/blas-microbenchmark.html#OUTPUT).

### "OMP_NUM_THREADS is ignored!"

`-t` sets the thread count and wins over the library's environment variable when the two disagree. See [THREADS](https://mathieucaissa.github.io/blas-microbenchmark/blas-microbenchmark.html#THREADS).

### "--layout is ignored", "--batch is ignored", "--matrix-dim2 is ignored"

The routine has no use for that option: a vector routine has no matrix layout; dtrmv, dtrsv, dtrmm and dtrsm are timed one call at a time; a square routine has no second dimension. The run goes on without it. See [OPTIONS](https://mathieucaissa.github.io/blas-microbenchmark/blas-microbenchmark.html#OPTIONS).

### Hardware counters are "not supported"

Most virtual machines, containers and WSL expose no hardware counters. On a real machine, `perf_event_paranoid` may need lowering. See [HARDWARE COUNTERS](https://mathieucaissa.github.io/blas-microbenchmark/blas-microbenchmark.html#HARDWARE_COUNTERS).

## The report

### `bmb_report` refuses a file

It reads results of its own major version only, and refuses anything else before writing a page, with the file and the reason: re-run the benchmark with the current version. See [What it accepts](https://mathieucaissa.github.io/blas-microbenchmark/bmb_report.html#What_it_accepts).

### Two curves for what I thought was one library

A series is a backend, a library version, a CPU, a label and a storage order: a different version string or a `--layout col` run is a series of its own. See [Series](https://mathieucaissa.github.io/blas-microbenchmark/bmb_report.html#Series).

### Is the difference between two libraries real?

Run each command several times, each into its own file: the report shows how far the runs spread, and draws a point hollow when the difference is within that noise. See [Repeated runs and noise](https://mathieucaissa.github.io/blas-microbenchmark/bmb_report.html#Repeated_runs_and_noise).
