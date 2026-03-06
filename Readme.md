# Cannon's Algorithm Matrix Multiplication

This repository contains two C implementations related to Cannon-style matrix multiplication:

1. `cannon.c`: a Pilot-based implementation.
2. `MPI/mmult_cannon.c`: an MPI reference/example implementation.

The goal of this README is operational: how to build, run, and debug each path based on the current source code.

## Repository layout

- `cannon.c` - Pilot implementation.
- `Makefile` - build for `cannon.c` (expects a Pilot install).
- `matrices/` - sample integer matrices for `cannon.c`.
- `MPI/mmult_cannon.c` - MPI implementation.
- `MPI/Makefile` - build for MPI version.
- `MPI/data/` - input matrices for MPI version.
- `matGenerator.c` - utility that generates a matrix file (`output.txt`).

## 1) Pilot implementation (`cannon.c`)

### Build

From repository root:

```bash
make cannon
```

`Makefile` is configured for a legacy SHARCNET/Pilot environment. At minimum, update:

- `PILOTHOME`
- compiler flags (`mpicc -intel`, linker paths) to match your local toolchain

### Run

From repository root:

```bash
./cannon matrices
```

### Interface and behavior (verified from source)

- CLI usage is fixed: `cannon <matricesdir>`.
- The program reads **every file** in the target directory using `ls <dir>` and tries to parse each as a matrix.
- Matrix elements are `int`, and output matrix values are accumulated as `int`.
- Work partitioning requires:
  - `dimensions * dimensions % workers == 0`
  - where `workers` comes from `PI_Configure(...) - 1` (with serial fallback handling inside `calcWorkSize`).
- Full result matrix is printed to stdout.

### Practical constraints/pitfalls

- Keep only intended matrix files in the input directory (extra files can break parsing or alter matrix ordering).
- Very large matrices produce very large stdout output.
- Integer overflow is possible for large values because the implementation uses `int`.

## 2) MPI implementation (`MPI/mmult_cannon.c`)

### Build

From repository root:

```bash
make -C MPI
```

### Run

Run from the `MPI` directory so `./data/...` paths resolve:

```bash
cd MPI
mpirun -np 4 ./mmult_cannon
```

### Interface and behavior (verified from source)

- Input files are hard-coded:
  - `./data/mdata1.inp`
  - `./data/mdata2.inp`
- Process topology requires a perfect square process count:
  - `p_proc = sqrt(world_size)`
  - program exits unless `p_proc * p_proc == world_size`
- Matrix compatibility checks:
  - `A.cols == B.rows`
  - all matrix dimensions must be divisible by `p_proc`
- Output on rank 0 includes:
  - Matrix A, Matrix B, Matrix C
  - serial verification matrix
- `Time taken: ...` is printed by every rank (not rank 0 only).

## Input file format

Both implementations expect matrix files in this shape:

```text
<rows> <cols>
<r0c0> <r0c1> ... <r0cN>
...
```

Example (2x2):

```text
2 2
1 2
3 4
```

## Quick local test workflow (small matrices)

Default sample files are large (500x500) and create very large logs/output.
For local verification, use small matrices first (for example 4x4) and then run the same commands above.

## Troubleshooting

- **`Can't open input file for Matrix A/B` (MPI)**  
  Run from `MPI/` or update file paths in source.

- **`Number of Processors should be perfect square` (MPI)**  
  Choose `-np` as 1, 4, 9, 16, ...

- **`Matrices can't be divided among processors equally` (MPI)**  
  Ensure row/column sizes are divisible by `sqrt(np)`.

- **`ERROR: Dimension^2 % Processors != 0` (Pilot)**  
  Adjust matrix dimension or worker count so partitioning divides evenly.

- **Linker errors for Pilot libraries**  
  Update `Makefile` (`PILOTHOME`, compiler, and linker flags) for your environment.

## Notes

- The MPI source is an external reference program bundled in this repository.
- Historical context and references:
  - L. E. Cannon (1969)
  - H. J. Lee, J. P. Robertson, J. A. B. Fortes (1997)