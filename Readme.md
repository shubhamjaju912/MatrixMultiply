# Cannon's Algorithm Matrix Multiplication

This repository contains two distributed matrix-multiplication implementations:

- `cannon.c`: a Pilot-based implementation written for SHARCNET.
- `MPI/mmult_cannon.c`: an MPI Cartesian-topology Cannon implementation (example code adapted for timing comparisons).

The previous README mostly described project history. This version focuses on how the code works today, how to run it, and what constraints are enforced by the source.

## Repository layout

- `cannon.c` - Pilot implementation (root program).
- `Makefile` - builds `cannon` using Pilot headers/libs.
- `matGenerator.c` - helper program that writes one matrix file (`output.txt`).
- `matrices/` - sample matrix inputs for `cannon` (large 500x500 files).
- `MPI/mmult_cannon.c` - MPI baseline implementation.
- `MPI/Makefile` - builds `mmult_cannon`.
- `MPI/data/` - input files used by the MPI implementation.

## Implementation overview

### 1) Pilot path (`cannon.c`)

High-level flow:

1. Configure Pilot and derive worker count from `PI_Configure(&argc, &argv) - 1`.
2. Load matrix files from the provided input directory.
3. Build a reference table for Cannon shifts.
4. Partition global work into `N` blocks, where `N` is worker count (or serial path when `N == 0`).
5. Run worker processes (or serial fallback), gather results, print full result matrix.

Important implementation details:

- Matrix data type is `int` throughout.
- The code assumes two matrices are available for multiplication (`A` and `B`) and indexes them as square matrices using a single shared dimension.
- Work partitioning requires matrix element count divisibility by worker count (`dimension^2 % workers == 0`).

### 2) MPI path (`MPI/mmult_cannon.c`)

High-level flow:

1. Initialize MPI and construct a 2D Cartesian process mesh (`sqrt(P) x sqrt(P)`).
2. Root rank reads `./data/mdata1.inp` and `./data/mdata2.inp`.
3. Scatter blocks, perform initial Cannon alignment, iterate shift/multiply stages.
4. Gather result on rank 0 and print matrices plus a serial check.

Important implementation details:

- Matrix data type is `float`.
- Process count must be a perfect square (enforced in `SetUp_Mesh`).
- Matrix dimensions must be divisible by `sqrt(P)` to distribute blocks evenly.

## Input format

Both implementations read text matrices in the same basic format:

```text
<rows> <cols>
v11 v12 v13 ...
v21 v22 v23 ...
...
```

Example header from included datasets:

```text
500 500
```

## Build and run

### Prerequisites

- C compiler and MPI toolchain.
- For `cannon.c`: Pilot headers and libraries available at the path configured in root `Makefile`.

### A) Build and run `cannon` (Pilot)

1. Update `PILOTHOME` in root `Makefile` to your local Pilot installation.
2. Build:

```bash
make cannon
```

3. Run on SHARCNET-style scheduler (commands used by this project):

- Serial (1 process total, so worker count resolves to 0):

```bash
sqsub -q mpi -r 2 -n 1 -o log1 ./cannon matrices
```

- Parallel (N processes total):

```bash
sqsub -q mpi -r 2 -n N -o logN ./cannon matrices
```

Program usage (from code):

```text
cannon matricesdir
```

### B) Build and run `mmult_cannon` (MPI baseline)

```bash
cd MPI
make
```

`MPI/mmult_cannon.c` reads fixed paths:

- `./data/mdata1.inp`
- `./data/mdata2.inp`

Run with your MPI launcher/scheduler using a perfect-square process count.

## Constraints and pitfalls

### Pilot `cannon.c`

- Expects a matrix directory argument; otherwise exits with:
  - `USAGE: cannon matricesdir`
- Requires matrices with matching row dimension; failures surface as:
  - `ERROR: There was problem loading the matrices!`
- Work partitioning constraint:
  - `dimension^2 % workers == 0`
- Uses `int`; large values can overflow during multiplication/accumulation.
- The program is written around multiplying two matrices. Keep only the intended pair in the input directory to avoid ambiguous file-selection behavior.

### MPI `mmult_cannon.c`

- Requires both input files in `MPI/data/`.
- Requires compatible dimensions for multiplication (`A.cols == B.rows`).
- Requires equal block divisibility by process mesh dimension (`sqrt(P)`).
- Requires process count to be a perfect square.

## Troubleshooting checklist

1. **Build fails for `cannon` with missing Pilot headers/libs**
   - Verify `PILOTHOME` in root `Makefile`.
2. **`Can't open input file for Matrix A/B ..` in MPI path**
   - Confirm `MPI/data/mdata1.inp` and `MPI/data/mdata2.inp` exist and are readable.
3. **`Number of Processors should be perfect square`**
   - Use 1, 4, 9, 16, ... MPI processes.
4. **`Matrices can't be divided among processors equally`**
   - Ensure matrix dimensions are divisible by `sqrt(P)` for MPI, and by worker partition rules for `cannon`.
5. **Unexpected or negative values in Pilot results**
   - Check for integer overflow (`int` arithmetic in `cannon.c`).

## Developer workflow (quick)

1. Generate a matrix with:

```bash
cc matGenerator.c -o matgen
./matgen
```

2. `matGenerator` writes `output.txt`; run it twice and rename/copy outputs to create the two matrix files you want to multiply.
3. Place the pair in `matrices/` (or another directory) and run `./cannon <dir>` via your scheduler.

## References

- L. E. Cannon (1969), *A Cellular Computer To Implement The Kalman Filter Algorithm*.
- H. J. Lee, J. P. Robertson, J. A. B. Fortes (1997), *Generalized Cannon's algorithm for parallel matrix multiplication*.
