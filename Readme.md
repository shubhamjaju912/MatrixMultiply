# Cannon's Algorithm Matrix Multiplication

This repository contains two matrix-multiplication implementations:

1. `cannon.c`: a Pilot-based implementation written for SHARCNET-style environments.
2. `MPI/mmult_cannon.c`: an MPI Cartesian-grid implementation (external reference code, with local timing edits).

The old README focused on project history. This version is an operational guide for running, debugging, and extending the current code.

## Repository layout

- `cannon.c` - Pilot-based matrix multiplication entrypoint.
- `Makefile` - builds `cannon` with Pilot + SHARCNET-specific toolchain flags.
- `matrices/` - large sample input matrices (text format).
- `matGenerator.c` - helper that generates one matrix file (`output.txt`) in repository root.
- `MPI/mmult_cannon.c` - MPI implementation using Cartesian topology.
- `MPI/cart.h` - mesh topology struct/constants.
- `MPI/data/` - MPI input matrices expected by `mmult_cannon.c`.
- `MPI/Makefile` - builds the MPI executable.

## Architecture and workflows

### 1) Pilot path (`cannon.c`)

High-level flow:

1. `main()` configures Pilot via `PI_Configure`, expects exactly one CLI argument: matrix directory.
2. `loadMatrices()` scans the directory and loads matrix files into a linked list.
3. `computeRef()` initializes and updates the Cannon reference table used for block shifts.
4. `process()` computes work block dimensions, creates a work queue, and either:
   - dispatches worker processes (`slave`) through Pilot channels, or
   - runs serial fallback (`slaveFunc`) when worker count is zero.
5. Result matrix is printed to stdout.

Important interface behavior:

- Program usage is strict: `cannon <matricesdir>`.
- The runtime process count comes from Pilot (`PI_Configure(...) - 1` in code), not from a separate CLI flag.
- Only two loaded matrices are actually used in multiplication (`matrices->next` and `matrices->next->next`).

### 2) MPI path (`MPI/mmult_cannon.c`)

High-level flow:

1. Initializes MPI and 2D Cartesian communicators (`SetUp_Mesh`).
2. Root rank reads:
   - `./data/mdata1.inp`
   - `./data/mdata2.inp`
3. Matrix metadata is broadcast.
4. Matrices are block-scattered across the process grid.
5. Cannon shifts (`MPI_Sendrecv_replace`) + local block multiply for each stage.
6. Blocks are gathered and reassembled on rank 0.
7. Program prints matrix A/B/C, computes serial verification, and prints elapsed time.

## Input format

Both implementations read plain text matrices in this format:

```text
<rows> <cols>
<row 0 values...>
<row 1 values...>
...
```

Example:

```text
3 3
1 2 3
4 5 6
7 8 9
```

Current sample files under `matrices/` and `MPI/data/` are `500 x 500`.

## Build and run

### Pilot build (`cannon.c`)

```bash
make
```

Notes:

- Top-level `Makefile` expects a legacy SHARCNET environment (`mpicc -intel`, Pilot headers/libs, Intel and SHARCNET library paths).
- Update `PILOTHOME` in `Makefile` to your local Pilot installation.

Run interface:

```bash
./cannon matrices
```

Legacy scheduler usage from original project docs:

```bash
sqsub -q mpi -r 2 -n 1 -o log1 ./cannon matrices
sqsub -q mpi -r 2 -n N -o logN ./cannon matrices
```

### MPI build (`MPI/mmult_cannon.c`)

```bash
cd MPI
make
```

Run (example):

```bash
mpirun -np 4 ./mmult_cannon
```

The binary reads from `MPI/data/` using fixed relative paths in code.

## Constraints and pitfalls

### Pilot (`cannon.c`)

- Matrices must be loadable from one directory argument.
- Matrix row count is validated to be consistent across loaded files.
- Work partition check enforces: `dimensions^2 % numProcs == 0`.
- In practice, choose process counts that produce clean block factors for the matrix size to avoid uneven partitions.
- Directory scanning uses `ls` and list insertion at head; matrix selection depends on discovered file order.
- Program prints the full result matrix; large dimensions produce very large logs.

### MPI (`MPI/mmult_cannon.c`)

- Process count must be a perfect square (`sqrt(size)` grid).
- Matrix dimensions must be divisible by grid width (`p_proc`).
- Input files are hardcoded to `./data/mdata1.inp` and `./data/mdata2.inp`.
- `Time taken` is printed by all ranks, not only root.

## Troubleshooting runbook

### `make: mpicc: No such file or directory`

Cause: MPI compiler wrapper is not installed or not on `PATH`.

Fix: install an MPI distribution (OpenMPI/MPICH) and ensure `mpicc` is available.

### `USAGE: cannon matricesdir`

Cause: incorrect CLI arguments to `cannon`.

Fix: run with exactly one argument (directory containing matrix files), e.g. `./cannon matrices`.

### `ERROR: Dimension^2 % Processors != 0`

Cause: selected worker/process count cannot evenly partition matrix cells under current logic.

Fix: choose a different process count compatible with matrix dimensions.

### `Number of Processors should be perfect square`

Cause: MPI rank count is not `k^2`.

Fix: launch with counts like `1, 4, 9, 16, ...`.

### `Matrices can't be divided among processors equally`

Cause: matrix dimensions are not divisible by MPI grid width.

Fix: use a process grid and matrix size that divide evenly.

## References

- Original Cannon reference: Cannon, L. E. (1969), *A Cellular Computer To Implement The Kalman Filter Algorithm*.
- Generalized Cannon reference: Lee, H. J., Robertson, J. P., & Fortes, J. A. (1997), *Generalized Cannon's algorithm for parallel matrix multiplication*.
- External MPI example source for `mmult_cannon.c`: http://www.cs.umanitoba.ca/~comp4510/examples.html
