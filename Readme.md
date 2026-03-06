# Cannon's Algorithm Matrix Multiply (Pilot + MPI)

This repository contains two matrix-multiplication implementations based on Cannon-style block
shifting:

- `cannon.c`: Pilot-based implementation used by this project.
- `MPI/mmult_cannon.c`: MPI reference implementation (included for comparison).

## Repository layout

- `cannon.c` - Pilot implementation; executable name: `cannon`
- `Makefile` - top-level build for `cannon.c` (contains SHARCNET-era defaults)
- `MPI/mmult_cannon.c` - MPI implementation; executable name: `mmult_cannon`
- `MPI/Makefile` - build file for the MPI implementation
- `matrices/1.txt`, `matrices/2.txt` - sample matrix inputs used by `cannon`
- `MPI/data/mdata1.inp`, `MPI/data/mdata2.inp` - sample matrix inputs used by `mmult_cannon`
- `matGenerator.c` - helper utility to generate one matrix file (`output.txt`)
- `pilot-2.0.tar.gz` - bundled Pilot source/archive

## Input format (both implementations)

Matrix files start with dimensions, followed by row-major values:

```text
<rows> <cols>
v11 v12 ... v1n
v21 v22 ... v2n
...
```

Example (2x2):

```text
2 2
1 2
3 4
```

## Interface and runtime behavior

### Pilot program (`cannon.c`)

CLI:

```bash
./cannon <matrix_directory>
```

Important behavior from source:

- The program scans all files in `<matrix_directory>` and loads matrices from them.
- Computation path uses exactly two loaded matrices (`A` and `B`); keep the directory clean.
- Matrix assignment depends on directory listing order, because files are loaded from `ls` output.
- It assumes square matrices and enforces matching row dimension across loaded matrices.
- Work partition requires `N^2 % workers == 0` where `N` is matrix dimension.
- Worker count comes from `PI_Configure(...) - 1`; single-process execution follows the serial path.

### MPI reference program (`MPI/mmult_cannon.c`)

Runtime behavior:

- Reads fixed files relative to `MPI/` working directory:
  - `./data/mdata1.inp`
  - `./data/mdata2.inp`
- Requires a perfect-square process count (`p x p` Cartesian grid).
- Requires matrix multiplication compatibility (`A.cols == B.rows`).
- Requires each dimension to be divisible by `p`.

## Build and run

### 1) MPI reference (`MPI/mmult_cannon.c`)

Build:

```bash
make -C MPI
```

Run (from inside `MPI/` so `./data/...` resolves correctly):

```bash
cd MPI
mpirun -np 4 ./mmult_cannon
```

### 2) Pilot implementation (`cannon.c`)

The top-level `Makefile` is configured for a historical SHARCNET environment:

- hardcoded `PILOTHOME = /work/wgardner/pilot`
- `mpicc -intel` compiler wrapper
- cluster-specific library paths in `LDFLAGS`

Build steps typically required:

1. Unpack `pilot-2.0.tar.gz`.
2. Update `PILOTHOME`, compiler, and link flags in `Makefile` to match your environment.
3. Build:

```bash
make
```

Run example (scheduler-style command used in this project):

```bash
sqsub -q mpi -r 2 -n 4 -o log4 ./cannon matrices
```

Or directly, if your Pilot runtime launches locally:

```bash
./cannon matrices
```

## Troubleshooting

- `mpicc: No such file or directory`
  - MPI toolchain is not installed or not on `PATH`.

- `pilot.h: No such file or directory` or `-lpilot` link errors
  - `PILOTHOME` / include / library flags are not configured for your local Pilot build.

- `ERROR: Dimension^2 % Processors != 0, please try a different number.`
  - For `cannon`, choose a worker/process count that evenly partitions `N^2`.

- `ERROR: There was problem loading the matrices!`
  - Check matrix directory path and file format (`rows cols` header + numeric matrix body).
  - Ensure matrices are compatible and the directory only contains the intended inputs.

- MPI run exits with processor-grid error
  - Use a perfect-square number of MPI ranks (e.g., 1, 4, 9, 16).

## Notes for developers

- `matGenerator.c` writes one matrix to `output.txt`; run it twice or copy/rename output if you
  need two generated inputs.
- Existing sample matrices are large (`500 x 500`) and produce large output.
- `MPI/1.log` and `MPI/4.log` are historical run artifacts.

## References

- L. E. Cannon, *A Cellular Computer To Implement The Kalman Filter Algorithm* (1969)
- H. J. Lee, J. P. Robertson, J. A. B. Fortes, *Generalized Cannon's algorithm for parallel matrix multiplication* (1997)
