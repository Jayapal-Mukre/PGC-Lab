# Experiment 6: Memory Optimization in CUDA

## Aim
Study how CUDA global-memory access patterns affect performance by comparing uncoalesced and coalesced matrix transpose kernels, then run naive matrix multiplication.

## Concepts demonstrated
- Global-memory coalescing across threads in a warp.
- Shared-memory tiling for a coalesced transpose.
- Shared-memory padding with a `32 x 33` tile to reduce bank conflicts.
- Naive matrix multiplication and its repeated global-memory reads.
- GPU timing with CUDA events, warm-up launches, and repeated measurements.
- Output verification against CPU reference calculations.

## Files
- `exp6.cu` — CUDA C++ implementation of both transpose kernels and naive matrix multiplication.

## Requirements
- NVIDIA GPU and a compatible NVIDIA driver.
- CUDA Toolkit (`nvcc`).
- On Windows, Visual Studio C++ build tools.

## Compile and run

Linux / Google Colab:
```bash
nvcc -O2 -o exp6 exp6.cu
./exp6
```

Windows (Developer Command Prompt):
```powershell
nvcc -O2 -o exp6.exe exp6.cu
.\exp6.exe
```

Optional matrix dimensions:
```bash
./exp6 2048 512
```
The first argument sets the transpose dimension; the second sets the matrix-multiplication dimension. Defaults are 4096 and 1024.

## Expected output
The program prints GPU information, average kernel times, effective transpose bandwidth, transpose speedup, matrix-multiplication GFLOPS, and PASS/FAIL verification results. Actual timings depend on the GPU and driver; record results from your own run rather than using illustrative values.

## Notes
The compiled Windows executable is not committed; rebuild it for the target machine using the CUDA Toolkit.
