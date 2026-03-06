# MatrixMultiply: Cannon's Algorithm Runbook

This repository contains two matrix-multiplication codepaths based on Cannon-style decomposition:

- `cannon.c`: Pilot-based implementation (project implementation).
- `MPI/mmult_cannon.c`: MPI baseline example used for comparison.

The goal of this document is to provide an operational reference for building, running, and troubleshooting both paths.

## Repository map

- `cannon.c` - Pilot implementation that reads matrices from a directory and multiplies two matrices.
- `Makefile` - legacy Pilot-oriented build for `cannon`.
- `matGenerator.c` - helper that generates one square matrix in `output.txt`.
- `matrices/` - sample integer inputs for `cannon.c`.
- `MPI/mmult_cannon.c` - MPI implementation using Cartesian topology.
- `MPI/Makefile` - build for `mmult_cannon`.
- `MPI/data/` - sample inputs for `mmult_cannon.c`.

## Input format (both codepaths)

Each matrix file begins with:

```text
<rows> <cols>
```

followed by row-major numeric values.

Example (3x3):

```text
3 3
1 2 3
4 5 6
7 8 9
```

## Verified constraints from source

### `cannon.c` (Pilot)

- Program usage is `./cannon <matrix_directory>`.
- The loader reads every file returned by `ls <matrix_directory>`.
- Runtime logic assumes exactly two matrices are available for multiplication.
- Matrices are expected to be square and of identical dimension.
- Worker partitioning requires `N^2 % workers == 0` (where `N` is matrix size).
- Arithmetic is `int`, so large values can overflow.

### `MPI/mmult_cannon.c` (MPI baseline)

- Input file paths are fixed: `./data/mdata1.inp` and `./data/mdata2.inp`.
- Process count must be a perfect square (`p = sqrt(num_procs)`).
- Matrix multiplication compatibility is enforced (`A.cols == B.rows`).
- Matrix dimensions must be divisible by `p` for block distribution.

## Build

### 1) Pilot implementation (`cannon.c`)

The root `Makefile` is configured for a legacy HPC environment and expects a Pilot installation:

1. Update `PILOTHOME` in `Makefile`.
2. Ensure the MPI compiler and Pilot libraries referenced in `LDFLAGS` exist.
3. Build:

```bash
make
```

Output binary: `./cannon`

### 2) MPI baseline (`MPI/mmult_cannon.c`)

```bash
make -C MPI
```

Output binary: `MPI/mmult_cannon`

If this fails with `mpicc: No such file or directory`, install/configure an MPI toolchain first.

## Run

### Run `cannon.c` (Pilot)

```bash
./cannon matrices
```

`cannon.c` obtains worker count from `PI_Configure(...)`. In scheduler-based environments, pass process count through the launcher (example from original workflow):

```bash
sqsub -q mpi -r 2 -n 4 -o log4 ./cannon matrices
```

### Run `mmult_cannon.c` (MPI baseline)

Run from the `MPI/` directory so relative data paths resolve:

```bash
cd MPI
mpirun -np 4 ./mmult_cannon
```

## Generating additional test matrices

`matGenerator.c` creates a single square matrix file named `output.txt`:

```bash
gcc matGenerator.c -o matGenerator
./matGenerator
```

You will be prompted for matrix size `N`. The output format matches the expected header/body structure.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `mpicc: No such file or directory` during build | MPI compiler missing | Install OpenMPI/MPICH and ensure `mpicc` is on `PATH`. |
| `USAGE: cannon matricesdir` | Missing matrix directory argument | Run as `./cannon <dir>`. |
| `ERROR: There was problem loading the matrices!` | Bad input files, parse failure, or incompatible dimensions | Ensure exactly two valid matrix files with matching square dimensions. |
| `ERROR: Dimension^2 % Processors != 0` | Worker count incompatible with matrix size | Choose workers dividing `N^2`. |
| `Number of Processors should be perfect square` (MPI) | `-np` is not 1, 4, 9, ... | Use a square process count. |
| `Matrices can't be divided among processors equally` (MPI) | Dimensions not divisible by `sqrt(np)` | Resize matrices or change process count. |
| Negative/wrong values for large inputs (`cannon.c`) | `int` overflow | Use smaller magnitudes or change implementation to wider types. |

## Notes for maintainers

- The comment header in `MPI/mmult_cannon.c` mentions "`<= 8` processes", but current runtime checks enforce perfect-square process counts and divisibility instead.
- To keep `cannon.c` deterministic, avoid extra files in the matrix directory; the loader reads all filenames in directory listing order.
