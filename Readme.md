# Cannon's Algorithm Matrix Multiply

This repository contains two matrix-multiplication implementations built around Cannon-style data movement:

- `cannon.c`: a Pilot-based implementation (integer matrices).
- `MPI/mmult_cannon.c`: an MPI implementation using Cartesian topology (float matrices).

The goal of this README is to document how the current code behaves today (interfaces, constraints, and runbook details) so it is easier to build, run, and troubleshoot.

## Repository layout

| Path | Purpose |
| --- | --- |
| `cannon.c` | Pilot implementation; reads matrices from a directory passed on CLI. |
| `Makefile` | Build recipe for `cannon` (configured for a legacy SHARCNET/Pilot environment). |
| `matGenerator.c` | Simple helper that writes a square matrix file named `output.txt`. |
| `matrices/` | Sample input directory used by `cannon` (`1.txt`, `2.txt`). |
| `MPI/mmult_cannon.c` | MPI Cannon implementation with 2D Cartesian communicators. |
| `MPI/cart.h` | Mesh topology struct definitions used by MPI implementation. |
| `MPI/data/` | Input files for MPI implementation (`mdata1.inp`, `mdata2.inp`). |
| `MPI/Makefile` | Build recipe for `mmult_cannon`. |

## Matrix file format

Both implementations expect text files starting with matrix dimensions:

```text
<rows> <cols>
v11 v12 v13 ...
v21 v22 v23 ...
...
```

Example (`3x3`):

```text
3 3
1 2 3
4 5 6
7 8 9
```

## Build and run

## 1) Pilot implementation (`cannon.c`)

### Build

From repository root:

```bash
make cannon
```

Important: the root `Makefile` is tuned for an older SHARCNET/Pilot environment (`mpicc -intel`, hard-coded library paths, `PILOTHOME`). You will usually need to edit compiler and library paths before build succeeds on a modern system.

### Run interface

`cannon` expects exactly one CLI argument:

```bash
./cannon <matrix_directory>
```

Historical scheduler usage from the original project docs:

```bash
sqsub -q mpi -r 2 -n 1 -o log1 ./cannon matrices
sqsub -q mpi -r 2 -n N -o logN ./cannon matrices
```

### Code-verified constraints

From `cannon.c`:

- It loads files by running `ls <matrix_directory>`.
- The multiply path uses `matrices->next` and `matrices->next->next` directly, so the directory must effectively provide exactly two valid matrix files.
- It enforces identical **row counts** across loaded files; behavior assumes square `N x N` matrices.
- Work partition requires `N^2 % workers == 0` (error otherwise).
- Output is printed as a full dense result matrix.

## 2) MPI implementation (`MPI/mmult_cannon.c`)

### Build

From `MPI/`:

```bash
make
```

### Run interface

From `MPI/`:

```bash
mpirun -np 4 ./mmult_cannon
```

The program reads input from fixed paths:

- `./data/mdata1.inp`
- `./data/mdata2.inp`

### Code-verified constraints

From `MPI/mmult_cannon.c`:

- Number of MPI processes must be a perfect square (`sqrt(size)^2 == size`).
- Matrix dimensions must satisfy multiplication compatibility (`A_cols == B_rows`).
- All matrix dimensions must be divisible by `sqrt(process_count)` for block distribution.
- Program prints Matrix A, B, C, then a serial recomputation for comparison, and timing output.

Note: the header comment says "`<= 8` processes", but the current code does not enforce that specific limit.

## Generating test input quickly

`matGenerator.c` generates one square matrix file (`output.txt`) with deterministic integer values:

```bash
gcc matGenerator.c -o matGenerator
./matGenerator
```

You can then copy/rename `output.txt` to create the input files expected by either workflow.

## Troubleshooting

### `cannon.c` errors

| Message | Meaning / likely fix |
| --- | --- |
| `USAGE: cannon matricesdir` | Pass exactly one directory argument. |
| `ERROR: There was problem loading the matrices!` | Directory missing, unreadable file, invalid matrix format, or inconsistent row counts. |
| `ERROR: Dimension^2 % Processors != 0` | Change worker count so `N^2` is divisible by worker count. |
| `ERROR: There was problem creating the reference table!` | Matrix dimensions were not initialized correctly (usually load/format issue). |

### `mmult_cannon.c` errors

| Message | Meaning / likely fix |
| --- | --- |
| `Can't open input file for Matrix A ..` / `Matrix B ..` | Run from `MPI/` and ensure `data/mdata1.inp` and `data/mdata2.inp` exist. |
| `Number of Processors should be perfect square` | Use process counts like `1, 4, 9, 16, ...`. |
| `Matrices Dimensions incompatible for Multiplication` | Fix matrix dimensions so `A_cols == B_rows`. |
| `Matrices can't be divided among processors equally` | Ensure row/column sizes are divisible by `sqrt(process_count)`. |

## Operational notes

- Current sample matrices in `matrices/` and `MPI/data/` are large (`500 x 500`), so default runs can be expensive and very verbose.
- For local debugging, prefer smaller matrices first, especially for the MPI path that prints full matrices.
