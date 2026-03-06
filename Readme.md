# Cannon's Algorithm Matrix Multiply (Pilot + MPI)

This repository contains two matrix multiplication executables:

1. `cannon.c`: a Pilot-based implementation that computes integer matrix multiplication.
2. `MPI/mmult_cannon.c`: an MPI Cartesian-topology Cannon implementation that computes float matrix multiplication.

The original project targeted SHARCNET-style HPC workflows, but the source is still useful for learning Cannon data movement and block decomposition.

## Repository map

- `cannon.c` - Pilot version (main workflow in `main -> process -> slave/slaveFunc`).
- `Makefile` - build for `cannon` (expects Pilot headers/libs).
- `MPI/mmult_cannon.c` - MPI Cannon example with Cartesian communicators.
- `MPI/Makefile` - build for `mmult_cannon`.
- `MPI/data/mdata1.inp`, `MPI/data/mdata2.inp` - MPI input matrices.
- `matrices/1.txt`, `matrices/2.txt` - sample inputs for `cannon`.
- `matGenerator.c` - helper that generates a square matrix file (`output.txt`).

## Input format

Both implementations read text matrix files with a header:

```text
<rows> <cols>
v11 v12 v13 ...
v21 v22 v23 ...
...
```

Example (`matGenerator.c` with `N=4`) produces:

```text
4 4
2 3 4 5
3 4 5 6
4 5 6 7
5 6 7 8
```

## Build and run

### 1) Pilot implementation (`cannon.c`)

#### Prerequisites

- MPI compiler toolchain (used by the Makefile via `mpicc`).
- Pilot library and headers (the Makefile uses `PILOTHOME`).
- A scheduler/runtime command to launch MPI jobs (project examples use `sqsub`).

#### Build

1. Extract `pilot-2.0.tar.gz` (or point to an existing Pilot install).
2. Edit `Makefile`:
   - set `PILOTHOME` to your Pilot path.
   - adjust `CC`/`LDFLAGS` for your MPI/compiler environment.
3. Build:

```bash
make
```

#### Run (original SHARCNET-style examples)

```bash
# 1 worker process
sqsub -q mpi -r 2 -n 1 -o log1 ./cannon matrices

# N worker processes
sqsub -q mpi -r 2 -n N -o logN ./cannon matrices
```

Program usage is:

```bash
./cannon <matrix-directory>
```

The directory should contain exactly two matrix files to avoid ambiguous file ordering.

### 2) MPI implementation (`MPI/mmult_cannon.c`)

#### Prerequisites

- MPI compiler/runtime (`mpicc`, `mpirun` or cluster equivalent).

#### Build

```bash
cd MPI
make
```

#### Run

Run from the `MPI/` directory so relative input paths resolve (`./data/mdata1.inp`, `./data/mdata2.inp`):

```bash
cd MPI
mpirun -np 4 ./mmult_cannon
```

## Constraints verified from source

### `cannon.c` constraints

- Requires one CLI argument (`USAGE: cannon matricesdir`).
- Loads matrix files from a directory and assumes compatible square matrices.
- Enforces `dimension^2 % num_workers == 0`; otherwise exits with:
  - `ERROR: Dimension^2 % Processors != 0, please try a different number.`
- Works on integer matrix values.
- Uses only the first two loaded matrices in internal linked-list order.

### `MPI/mmult_cannon.c` constraints

- Process count must be a perfect square (`sqrt(size)^2 == size`), otherwise:
  - `Number of Processors should be perfect square`
- Input dimensions must be multiplication-compatible (`cols(A) == rows(B)`), otherwise:
  - `Matrices Dimensions incompatible for Multiplication`
- Matrix dimensions must be divisible by `sqrt(num_procs)` for block distribution, otherwise:
  - `Matrices can't be divided among processors equally`

## Troubleshooting runbook

- **`mpicc: command not found`**
  - Install MPI toolchain (OpenMPI/MPICH) and ensure `mpicc` is on `PATH`.
- **`USAGE: cannon matricesdir`**
  - Pass the matrix directory argument, e.g. `./cannon matrices`.
- **`ERROR: There was problem loading the matrices!`**
  - Verify directory path and file readability.
  - Confirm matrix headers/data are well-formed.
- **`ERROR: Dimension^2 % Processors != 0 ...`**
  - Change worker count so `N*N` is divisible by workers.
- **`Can't open input file for Matrix A/B ..` (MPI)**
  - Run from `MPI/` or fix relative paths in source.
- **`Number of Processors should be perfect square` (MPI)**
  - Use 1, 4, 9, 16, ... ranks.
- **`Matrices can't be divided among processors equally` (MPI)**
  - Ensure each matrix dimension is divisible by `sqrt(ranks)`.

## Common pitfalls

- `cannon.c` input discovery is directory/listing based; extra files can change which two matrices are used.
- Top-level `Makefile` is environment-specific (`mpicc -intel`, SHARCNET library paths) and usually needs local edits.
- `MPI/mmult_cannon.c` uses hard-coded relative input files under `MPI/data/`.

## Notes and references

- The MPI example (`MPI/mmult_cannon.c`) is based on teaching material from the University of Manitoba examples.
- Original Cannon reference:
  - Cannon, L. E. (1969). *A Cellular Computer To Implement The Kalman Filter Algorithm*.
- Secondary reference used by the project:
  - Lee, H. J., Robertson, J. P., & Fortes, J. A. (1997). *Generalized Cannon's algorithm for parallel matrix multiplication*.
