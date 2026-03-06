# Cannon Matrix Multiplication (Pilot + MPI)

This repository contains two matrix-multiplication implementations related to Cannon's algorithm:

- `cannon.c`: a Pilot-based implementation that partitions work into rectangular blocks.
- `MPI/mmult_cannon.c`: an MPI Cartesian-topology implementation (reference/example code).

The goal of this document is to provide an accurate, code-verified runbook for building, running, and troubleshooting both paths.

## Repository layout

- `cannon.c` - Pilot implementation.
- `Makefile` - build rules for `cannon` (expects a Pilot installation).
- `matGenerator.c` - generates one matrix file (`output.txt`) interactively.
- `matrices/` - sample matrix inputs used by `cannon`.
- `MPI/mmult_cannon.c` - MPI implementation using 2D Cartesian communicators.
- `MPI/Makefile` - build rules for `mmult_cannon`.
- `MPI/data/` - input files consumed by `mmult_cannon`.

## Architecture overview

### 1) Pilot path (`cannon.c`)

High-level flow:

1. `main` reads a matrix directory argument (`cannon matricesdir`).
2. `loadMatrices` loads matrix files from that directory.
3. `computeRef` initializes/updates a reference table used for shift-style indexing.
4. `process` partitions output space and dispatches blocks to workers (`PI_CreateProcess`), or falls back to local execution when worker count is zero.
5. Result matrix is printed to stdout.

Important implementation details:

- Arithmetic is `int`-based throughout.
- Matrix files are loaded by listing the input directory; the code does not filter by extension.
- The worker-count-dependent constraint is enforced in `calcWorkSize`: `dimensions^2 % workers == 0`.

### 2) MPI path (`MPI/mmult_cannon.c`)

High-level flow:

1. Initializes MPI and creates a 2D Cartesian topology (`SetUp_Mesh`).
2. Root rank reads `./data/mdata1.inp` and `./data/mdata2.inp`.
3. Dimensions and data are broadcast/scattered across processes.
4. Performs initial alignment and staged Cannon shifts (`MPI_Sendrecv_replace`).
5. Gathers result blocks to rank 0 and prints matrices/results.

Important implementation details:

- Uses `float` matrix elements.
- Requires process count to be a perfect square.
- Requires block-divisible dimensions based on `sqrt(process_count)`.

## Input formats and constraints

### `cannon.c` input format (directory of files)

Each matrix file format:

```text
<rows> <cols>
<row 0 values...>
<row 1 values...>
...
```

Constraints enforced or implied by code:

- Matrices must be square (`rows == cols`) for algorithm correctness.
- Loaded matrices must share the same dimension.
- The code assumes two matrices are used for multiplication.
- Worker partitioning requires `N^2 % workers == 0` where `N` is matrix dimension.
- Integer overflow is possible for large values/dimensions because `int` is used.

### `mmult_cannon.c` input format (`MPI/data/*.inp`)

Files read (fixed paths):

- `MPI/data/mdata1.inp`
- `MPI/data/mdata2.inp`

Each file begins with matrix dimensions, followed by matrix data values.

Constraints enforced by code:

- `A_cols == B_rows`
- Number of MPI processes must be a perfect square.
- Each matrix dimension must be divisible by `sqrt(num_processes)`.

## Build instructions

### Build Pilot implementation

From repository root:

```bash
make
```

Before building, review `Makefile`:

- `PILOTHOME` must point to your Pilot installation.
- Compiler and linker flags are environment-specific (`mpicc -intel`, SHARCNET-era library paths).

If your toolchain differs, update the flags for your environment.

### Build MPI implementation

```bash
make -C MPI
```

This compiles `MPI/mmult_cannon.c` into `MPI/mmult_cannon`.

## Run instructions

### Run `cannon` (Pilot)

From repository root:

```bash
./cannon matrices
```

The program expects exactly one argument: the matrix directory.

The historical SHARCNET submission examples from the original project were:

```bash
sqsub -q mpi -r 2 -n 1 -o log1 ./cannon matrices
sqsub -q mpi -r 2 -n N -o logN ./cannon matrices
```

Use the launcher appropriate for your Pilot/MPI environment.

### Run `mmult_cannon` (MPI)

From `MPI/`:

```bash
mpirun -np 4 ./mmult_cannon
```

Replace `4` with any perfect-square process count compatible with your input dimensions.

## Troubleshooting runbook

### `cannon.c` failures

- `USAGE: cannon matricesdir`
  - Cause: missing/extra CLI args.
  - Fix: pass exactly one directory argument.

- `ERROR: There was problem loading the matrices!`
  - Cause: unreadable file, malformed matrix file, or inconsistent dimensions.
  - Fix: verify all files in input directory are valid matrix files with matching dimensions.

- `ERROR: Dimension^2 % Processors != 0, please try a different number.`
  - Cause: worker count incompatible with matrix size.
  - Fix: choose a worker count that divides `N^2`.

### `mmult_cannon.c` failures

- `Can't open input file for Matrix A/B ..`
  - Cause: missing `MPI/data/mdata1.inp` or `MPI/data/mdata2.inp`.
  - Fix: verify working directory is `MPI/` and files exist.

- `Number of Processors should be perfect square`
  - Cause: invalid MPI process count.
  - Fix: use `-np` values like 1, 4, 9, 16, ...

- `Matrices Dimensions incompatible for Multiplication`
  - Cause: `A_cols != B_rows`.
  - Fix: provide compatible matrix dimensions.

- `Matrices can't be divided among processors equally`
  - Cause: dimensions not divisible by `sqrt(np)`.
  - Fix: adjust matrix sizes or process count.

## Developer workflow tips

- For quick custom data generation, compile and run `matGenerator.c`; it writes `output.txt`.
- Keep dedicated input directories clean: avoid non-matrix files in `matrices/` because `cannon.c` scans all entries.
- Start with small matrices when changing algorithm logic to keep output readable and debug cycles short.
