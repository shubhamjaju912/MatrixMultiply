# Cannon's Algorithm Matrix Multiplication

This repository contains two matrix-multiplication implementations based on Cannon-style block shifting:

- `cannon.c`: Pilot-based implementation (project code).
- `MPI/mmult_cannon.c`: MPI Cartesian-topology implementation (example/reference code).

## Repository layout

- `cannon.c` - Pilot implementation, matrix loading, work partitioning, and result aggregation.
- `Makefile` - Build rules for `cannon` (requires Pilot installation paths).
- `matGenerator.c` - Utility that generates one matrix file (`output.txt`) in the expected format.
- `matrices/` - Sample input matrices for `cannon`.
- `MPI/mmult_cannon.c` - MPI implementation using `MPI_Cart_create` and block shifts.
- `MPI/cart.h` - Mesh topology struct/constants used by MPI implementation.
- `MPI/Makefile` - Build rule for `mmult_cannon`.
- `MPI/data/` - Input matrices used by the MPI implementation.

## Architecture and codepaths

### 1) Pilot implementation (`cannon.c`)

High-level flow:

1. `loadMatrices(...)` loads matrices from the provided directory.
2. `computeRef()` initializes and advances the reference mapping used for Cannon-style shifts.
3. `process(...)` partitions output cells into work blocks and assigns them to Pilot workers.
4. Workers (`slave`) compute local blocks and send partial results to main process.
5. Main process prints the final matrix (`report()`).

Key interface:

```bash
./cannon <matrix_directory>
```

### 2) MPI implementation (`MPI/mmult_cannon.c`)

High-level flow:

1. Reads `./data/mdata1.inp` and `./data/mdata2.inp` (from `MPI/` working directory).
2. Builds a 2D periodic Cartesian grid (`SetUp_Mesh`).
3. Scatters block matrices to all ranks.
4. Performs initial Cannon alignment and iterative shift-multiply stages.
5. Gathers and prints result on rank 0.

Key interface:

```bash
mpirun -np <proc_count> ./mmult_cannon
```

## Input format

Both implementations expect matrix files in this format:

1. First line: `<rows> <cols>`
2. Remaining lines: matrix values in row-major order

Example (2x2):

```text
2 2
1 2
3 4
```

## Build and run

### Build Pilot version

`Makefile` expects a valid Pilot installation path in `PILOTHOME`.

```bash
# from repo root
make
```

Run:

```bash
./cannon matrices
```

Cluster scheduler example (legacy SHARCNET style used by this project):

```bash
sqsub -q mpi -r 2 -n 1 -o log1 ./cannon matrices
sqsub -q mpi -r 2 -n <N> -o logN ./cannon matrices
```

### Build MPI version

```bash
# from repo root
make -C MPI
```

Run (from inside `MPI/` so `./data/...` paths resolve):

```bash
cd MPI
mpirun -np 4 ./mmult_cannon
```

## Constraints and pitfalls

### Pilot (`cannon.c`)

- Designed for two square matrices of the same size.
- Scheduler constraint in `calcWorkSize`: matrix cell count must divide evenly by worker partitioning (`N^2 % workers == 0` check in code).
- Uses `int` arithmetic for multiplication/accumulation (overflow is possible on large values).
- Matrix directory should contain only the two intended input matrices; extra files are not part of the documented workflow.

### MPI (`MPI/mmult_cannon.c`)

- Process count must be a perfect square (`sqrt(size) * sqrt(size) == size`).
- Matrix dimensions must be compatible for multiplication (`A.cols == B.rows`).
- Matrix dimensions must be divisible by `sqrt(proc_count)` for block distribution.
- Inputs are hardcoded to `MPI/data/mdata1.inp` and `MPI/data/mdata2.inp`.

## Troubleshooting

- `USAGE: cannon matricesdir`
  - Pass exactly one argument: the input directory path.
- `ERROR: Dimension^2 % Processors != 0`
  - Adjust process/worker count so work partitions evenly.
- `Can't open input file for Matrix A/B`
  - For MPI version, run from `MPI/` and ensure `MPI/data/mdata1.inp` and `MPI/data/mdata2.inp` exist.
- `Number of Processors should be perfect square`
  - Use `-np 1, 4, 9, 16, ...`.
- `Matrices can't be divided among processors equally`
  - Choose matrix sizes divisible by `sqrt(np)`.

## Developer workflow tips

- Generate quick synthetic data with:

```bash
cc matGenerator.c -o matGenerator
./matGenerator
```

This writes `output.txt` in the expected matrix format. Copy/rename it into `matrices/` or `MPI/data/` as needed.

## References

- Cannon, L. E. (1969). *A Cellular Computer To Implement The Kalman Filter Algorithm*.
- Lee, H. J., Robertson, J. P., & Fortes, J. A. (1997). *Generalized Cannon's algorithm for parallel matrix multiplication*.
