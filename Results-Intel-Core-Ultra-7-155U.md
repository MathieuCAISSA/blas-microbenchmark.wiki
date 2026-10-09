OpenBLAS 0.3.26 against BLIS 0.9.0 on a laptop, measured with blas-microbenchmark 1.4.0 on 2026-10-09. What the page draws, not a verdict on either library: one machine, under WSL2.

## The machine

| | |
|---|---|
| CPU | Intel Core Ultra 7 155U: 14 logical CPUs, hybrid (2 performance cores with 2 threads each, 10 efficiency cores), 1 NUMA node |
| Caches | L1d 48K, L1i 64K, L2 2M, L3 12M |
| OS | Linux 6.6.87.1 (WSL2) x86_64; no CPU frequency governor or turbo exposed, so the results record none |
| Libraries | OpenBLAS 0.3.26 (`libopenblas-dev`, Ubuntu 24.04, `DYNAMIC_ARCH`, Haswell kernels); BLIS 0.9.0 (`libblis-openmp-dev`) |
| Built | the 1.4.0 release tarball, twice: `./configure --with-blas-backend=openblas`, then `=blis` |

## The commands

The README's, each run four times per library, alternating, each into its own file, so that the report can tell a difference from the noise:

```bash
for i in 1 2 3 4; do
    for lib in openblas blis; do       # with that library's build on PATH
        bmb_ddot  -v 1024:16777216         -o results/ddot-$lib-$i.json
        bmb_dgemm -m 128:2048 -t 1:8       -o results/dgemm-$lib-$i.json
        bmb_dgemv -m 256:4096 -M 256:4096  -o results/dgemv-$lib-$i.json
    done
done
bmb_report results/*.json > report.html
```

Every point was checked against a reference before it was timed.

## What it shows

- **dgemm**, square, at 2048: 47.4 GFLOP/s on one thread with OpenBLAS, 45.1 with BLIS; 165.2 and 162.3 on eight. From two threads to four, both gain far less than from one to two (99.5 to 116.0 for OpenBLAS): the third and fourth threads likely run on efficiency cores. At 256 on eight threads, BLIS reaches 0.4× OpenBLAS (67.6 against 171.2 GFLOP/s), a difference beyond the noise; from 1024 up the two are within it.
- **ddot** peaks in L1, at 21.6 GFLOP/s for OpenBLAS (2048 elements) and 16.6 for BLIS (1024), and both fall to about 3.3 once the vectors leave L3: memory bandwidth.
- **dgemv**, one thread, is faster with BLIS at both ends of the grid: 21.8 against 17.1 GFLOP/s at 256 × 256, 7.7 against 6.4 at 4096 × 4096.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/images/intel-core-ultra-7-155u/dgemm-ratio-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/images/intel-core-ultra-7-155u/dgemm-ratio-light.png" alt="dgemm, BLIS relative to OpenBLAS at 8 threads: 0.4x at 256, within noise from 1024 up" width="49%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/images/intel-core-ultra-7-155u/dgemm-threads-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/images/intel-core-ultra-7-155u/dgemm-threads-light.png" alt="dgemm GFLOP/s at 1, 2, 4 and 8 threads at 2048, OpenBLAS and BLIS, against ideal scaling" width="49%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/images/intel-core-ultra-7-155u/ddot-size-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/images/intel-core-ultra-7-155u/ddot-size-light.png" alt="ddot GFLOP/s against vector size, four runs each, the caches marked" width="49%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/images/intel-core-ultra-7-155u/dgemv-shapes-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/images/intel-core-ultra-7-155u/dgemv-shapes-light.png" alt="dgemv heatmaps of GFLOP/s over M and N, OpenBLAS and BLIS" width="49%">
</picture>

## The files

The 24 result files and the report, to compare with yours: save the report and open it in a browser, or pass the JSON files to `bmb_report` with your own.

- [report.html](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/report.html) (right-click, save)
- [ddot-blis-1.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/ddot-blis-1.json)
- [ddot-blis-2.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/ddot-blis-2.json)
- [ddot-blis-3.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/ddot-blis-3.json)
- [ddot-blis-4.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/ddot-blis-4.json)
- [ddot-openblas-1.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/ddot-openblas-1.json)
- [ddot-openblas-2.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/ddot-openblas-2.json)
- [ddot-openblas-3.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/ddot-openblas-3.json)
- [ddot-openblas-4.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/ddot-openblas-4.json)
- [dgemm-blis-1.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemm-blis-1.json)
- [dgemm-blis-2.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemm-blis-2.json)
- [dgemm-blis-3.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemm-blis-3.json)
- [dgemm-blis-4.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemm-blis-4.json)
- [dgemm-openblas-1.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemm-openblas-1.json)
- [dgemm-openblas-2.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemm-openblas-2.json)
- [dgemm-openblas-3.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemm-openblas-3.json)
- [dgemm-openblas-4.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemm-openblas-4.json)
- [dgemv-blis-1.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemv-blis-1.json)
- [dgemv-blis-2.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemv-blis-2.json)
- [dgemv-blis-3.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemv-blis-3.json)
- [dgemv-blis-4.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemv-blis-4.json)
- [dgemv-openblas-1.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemv-openblas-1.json)
- [dgemv-openblas-2.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemv-openblas-2.json)
- [dgemv-openblas-3.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemv-openblas-3.json)
- [dgemv-openblas-4.json](https://raw.githubusercontent.com/wiki/MathieuCAISSA/blas-microbenchmark/results/intel-core-ultra-7-155u/dgemv-openblas-4.json)
