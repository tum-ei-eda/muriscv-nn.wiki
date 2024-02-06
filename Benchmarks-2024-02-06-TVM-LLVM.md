## Setup

### Simulator

- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)

### Toolchains

- **Scalar:** Self compiled on `master` branch of [riscv-gnu-toolchain](https://github.com/riscv-collab/riscv-gnu-toolchain)
- **Packed:** Self compiled using patches found in https://github.com/riscv-collab/riscv-gcc/pull/258 and https://github.com/riscvarchive/riscv-binutils-gdb/pull/257
- **Vector:** Self compiled using this working-branch: [`riscv-gcc-rvv-next`](https://github.com/riscv-collab/riscv-gcc/tree/riscv-gcc-rvv-next)

### Models

- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

### Package Versions

- MLonMCU : main
- TFLM :  main
- TVM :  Nightly Pre-Build 
- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2


### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes




## Results (Framework: tvm, Toolchain: llvm, Backend: tvmaot)


### Audio Wake Words (`aww`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Layout |  Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- |  ------ |  ---------- | ---------- |
| 33508602 | 2.146 | 109102 | 1.205 | 59508 | 3.097 | 55420 | 52434 | 0 |  NCHW | Default | - |
| 27511073 | 1.762 | 102506 | 1.133 | 59508 | 3.097 | 55420 | 45886 | 0 |  NHWC | Default | - |
| 13706216 | 0.878 | 102504 | 1.133 | 51336 | 2.672 | 55420 | 45824 | 0 |  NCHW | Autotuned | - |
| 27505623 | 1.761 | 102618 | 1.134 | 59508 | 3.097 | 55420 | 46006 | 0 |  NHWC | Autotuned | - |
| 15615223 | 1.0 | 90510 | 1.0 | 19212 | 1.0 | 35708 | 53154 | 0 |  - | muRISCV-NN | - |
| 4616202 | 0.296 | 90806 | 1.003 | 23676 | 1.232 | 35948 | 53102 | 128 |  - | muRISCV-NN | VEXT |
| 2926367 | 0.187 | 90806 | 1.003 | 23676 | 1.232 | 35948 | 53102 | 1024 |  - | muRISCV-NN | VEXT |


### Image Classification (`resnet`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Layout |  Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- |  ------ |  ---------- | ---------- |
| 144789099 | 2.479 | 218266 | 1.582 | 108420 | 1.953 | 162364 | 54650 | 0 |  NCHW | Default | - |
| 112394402 | 1.924 | 209182 | 1.516 | 108420 | 1.953 | 162364 | 45558 | 0 |  NHWC | Default | - |
| 53701816 | 0.92 | 212580 | 1.541 | 92236 | 1.661 | 162364 | 48832 | 0 |  NCHW | Autotuned | - |
| 112389726 | 1.924 | 209264 | 1.517 | 108420 | 1.953 | 162364 | 45648 | 0 |  NHWC | Autotuned | - |
| 58402822 | 1.0 | 137958 | 1.0 | 55516 | 1.0 | 86252 | 50122 | 0 |  - | muRISCV-NN | - |
| 12998264 | 0.223 | 138858 | 1.007 | 55516 | 1.0 | 86668 | 50490 | 128 |  - | muRISCV-NN | VEXT |
| 4636091 | 0.079 | 138858 | 1.007 | 55516 | 1.0 | 86668 | 50490 | 1024 |  - | muRISCV-NN | VEXT |


### Anomaly Detection (`toycar`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Layout |  Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- |  ------ |  ---------- | ---------- |
| 3404882 | 1.798 | 581370 | 1.841 | 5572 | 1.168 | 537196 | 42994 | 0 |  NCHW | Default | - |
| 3404882 | 1.798 | 581370 | 1.841 | 5572 | 1.168 | 537196 | 42994 | 0 |  NHWC | Default | - |
| 2245737 | 1.186 | 609080 | 1.929 | 6884 | 1.443 | 537196 | 70716 | 0 |  NCHW | Autotuned | - |
| 2245737 | 1.186 | 609080 | 1.929 | 6884 | 1.443 | 537196 | 70716 | 0 |  NHWC | Autotuned | - |
| 1893648 | 1.0 | 315742 | 1.0 | 4772 | 1.0 | 273004 | 41682 | 0 |  - | muRISCV-NN | - |
| 495844 | 0.262 | 315854 | 1.0 | 4772 | 1.0 | 273132 | 41658 | 128 |  - | muRISCV-NN | VEXT |
| 425182 | 0.225 | 315858 | 1.0 | 4772 | 1.0 | 273132 | 41662 | 1024 |  - | muRISCV-NN | VEXT |


### Visual Wake Words (`vww`)

|  Cycles   | Cycles(Relative) | Total ROM | Total ROM(Relative) | Total RAM | Total RAM(Relative) | ROM read-only | ROM code | VLEN |  Layout |  Kernels    | Extensions |
| --------- | ---------------- |---------- | ------------------- |---------- | ------------------- | ------------- | -------- | ---- |  ------ |  ---------- | ---------- |
| 96665969 | 2.067 | 545170 | 1.685 | 181032 | 2.113 | 462140 | 80930 | 0 |  NCHW | Default | - |
| 79940190 | 1.709 | 521128 | 1.611 | 181032 | 2.113 | 462140 | 56988 | 0 |  NHWC | Default | - |
| 42404607 | 0.907 | 525210 | 1.623 | 181032 | 2.113 | 462140 | 60770 | 0 |  NCHW | Autotuned | - |
| 79940191 | 1.709 | 521130 | 1.611 | 181032 | 2.113 | 462140 | 56990 | 0 |  NHWC | Autotuned | - |
| 46765905 | 1.0 | 323528 | 1.0 | 85664 | 1.0 | 264988 | 56444 | 0 |  - | muRISCV-NN | - |
| 11670539 | 0.25 | 324890 | 1.004 | 85664 | 1.0 | 265628 | 57058 | 128 |  - | muRISCV-NN | VEXT |
| 6884572 | 0.147 | 324890 | 1.004 | 85664 | 1.0 | 265628 | 57058 | 1024 |  - | muRISCV-NN | VEXT |






## Original data

Click [here](Benchmarks-2024-02-06-TVM-LLVM.csv) to download the raw files for this benchmark.