# Cannon Matrix Multiplication (Pilot + MPI)

This repository contains two Cannon-style matrix multiplication implementations:

- `cannon.c`: Pilot-based implementation (primary project code)
- `MPI/mmult_cannon.c`: MPI baseline implementation (imported reference)

The previous README was largely historical. This version is a runbook focused on setup, constraints, and troubleshooting that match the current source code.

## Repository map

- `cannon.c` - Pilot implementation, matrix loader, work partitioning, result assembly
- `Makefile` - build for `cannon.c` (expects Pilot installation and legacy HPC linker paths)
- `matGenerator.c` - helper utility that writes one matrix file (`output.txt`)
- `matrices/` - sample large input matrices for `cannon.c`
- `MPI/mmult_cannon.c` - MPI Cartesian-topology Cannon implementation
- `MPI/cart.h` - mesh metadata types and constants used by MPI version
- `MPI/data/` - input files consumed by `MPI/mmult_cannon.c`
- `MPI/Makefile` - build for MPI baseline

## Input format

Both implementations read plain text matrices in this shape:

1. First line: `<rows> <cols>`
2. Followed by `rows * cols` numeric values in row-major order

Example:

```txt
3 3
1 2 3
4 5 6
7 8 9
```

`matGenerator.c` can generate one square matrix in this format (`output.txt`).

## Build

### 1) Pilot implementation (`cannon.c`)

`Makefile` expects:

- an MPI compiler (`mpicc`)
- Pilot headers/libraries (for `#include <pilot.h>` and `-lpilot`)
- `PILOTHOME` set to your local Pilot install path

Build:

```bash
make
```

Notes:

- The checked-in `Makefile` links against legacy SHARCNET/Intel library directories. On modern systems you will likely need to edit `CC`, `CPPFLAGS`, and `LDFLAGS`.
- In this automation environment, `mpicc` is not installed, so builds are not runnable here as-is.

### 2) MPI baseline (`MPI/mmult_cannon.c`)

Build:

```bash
cd MPI
make
```

This uses `mpicc mmult_cannon.c -o mmult_cannon`.

## Run workflows

### Pilot path (`cannon`)

```bash
./cannon matrices
```

The program expects exactly one CLI argument: a directory containing matrix files.

Legacy cluster submission in older docs used `sqsub`, but `sqsub` is environment-specific and not required by the code itself.

### MPI baseline path (`MPI/mmult_cannon`)

Run from inside `MPI/` so relative input paths resolve:

```bash
cd MPI
mpirun -np <N> ./mmult_cannon
```

It reads:

- `./data/mdata1.inp`
- `./data/mdata2.inp`

## Verified runtime constraints (from code)

### `cannon.c`

- Usage: `cannon matricesdir` (`main`, `argc != 2` check)
- Matrix loader reads all files in the provided directory via `ls <dir>`
- Matrix row count must match across loaded files (`dimensions` check in `load`)
- Work partition requires:
  - `dimensions * dimensions % numProcs == 0` (`calcWorkSize`)
- Arithmetic type is `int` (risk of overflow on large values)

### `MPI/mmult_cannon.c`

- Number of MPI ranks must be a perfect square (`sqrt(size)` validation in `SetUp_Mesh`)
- Matrix dimensions must be compatible for multiplication (`NoofCols_A == NoofRows_B`)
- Each matrix dimension must be divisible by `p_proc` (mesh width)
- Input files are hard-coded relative paths under `MPI/data/`

Important clarification: a header comment in `mmult_cannon.c` says "`<= 8` processes", but that limit is not enforced in code. Actual constraints are perfect-square process count and divisibility checks above.

## Troubleshooting

### `cannon.c` errors

- `USAGE: cannon matricesdir`
  - Pass exactly one directory argument.
- `ERROR: There was problem loading the matrices!`
  - Directory missing, unreadable files, or invalid matrix file format.
- `ERROR: Dimension^2 % Processors != 0, please try a different number.`
  - Choose process count that evenly tiles the matrix element space.
- Link/compile errors involving `pilot.h` or `-lpilot`
  - Install Pilot and update `PILOTHOME`, include paths, and linker paths in `Makefile`.

### `MPI/mmult_cannon.c` errors

- `Can't open input file for Matrix A/B ..`
  - Run from `MPI/` directory or fix input paths.
- `Number of Processors should be perfect square`
  - Use `-np` values like `1, 4, 9, 16, ...`.
- `Matrices can't be divided among processors equally`
  - Ensure matrix row/column sizes are divisible by `sqrt(np)`.
- `Matrices Dimensions incompatible for Multiplication`
  - Ensure `A.cols == B.rows`.

## Common pitfalls

- `cannon.c` currently relies on directory listing order and linked-list insertion order when choosing matrices. Keep exactly two intended matrix files in the input directory to avoid ambiguity.
- `cannon.c` validates row counts but does not comprehensively validate all shape combinations before multiplication.
- Both programs print full result matrices, which is noisy and expensive for large inputs.

## Sources and attribution

- `cannon.c` is the project implementation.
- `MPI/mmult_cannon.c` is an imported MPI example baseline (historical reference implementation).
