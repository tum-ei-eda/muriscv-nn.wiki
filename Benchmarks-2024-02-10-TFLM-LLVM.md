## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)


### Toolchains



- LLVM/Clang:
  - TODO: Version
  - Linker: lld (TODO)
  - RISC-V GCC for Headers, libc,...


### Models


- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

- TODO: others!

### Package Versions

- MLonMCU : main

- TFLM :  a549448bb234cf3fed15ad5dabf83d06f82326ce



- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes




## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | ROM read-only | ROM code | VLEN |  Kernels    | Extensions | Auto-Vectorization |
| --------------:|-----------------:| ----------------:| -------------:| --------:| ----:|  ---------- | ---------- | -------------------|
| `43849979` (0.4x) | `146710` (0.863) | `36124` (1.0) | `62772` | `76266` | 0 | TFLM |  | - |
| `15555116` (1.0x) | `169970` (1.0) | `36124` (1.0) | `62780` | `98054` | 0 | muRISCV-NN |  | - |
| `6146274` (2.5x) | `178318` (1.049) | `36124` (1.0) | `62804` | `106222` | 128 | muRISCV-NN |  | - |
| `6146274` (2.5x) | `178318` (1.049) | `36124` (1.0) | `62804` | `106222` | 128 | muRISCV-NN |  | - |
| `3503075` (4.4x) | `175412` (1.032) | `36124` (1.0) | `62804` | `103288` | 128 | muRISCV-NN |  | - |
| `1612728` (9.6x) | `175412` (1.032) | `36124` (1.0) | `62804` | `103288` | 1024 | muRISCV-NN |  | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | ROM read-only | ROM code | VLEN |  Kernels    | Extensions | Auto-Vectorization |
| --------------:|-----------------:| ----------------:| -------------:| --------:| ----:|  ---------- | ---------- | -------------------|
| `134756807` (0.4x) | `188332` (0.924) | `68892` (1.0) | `101612` | `78716` | 0 | TFLM |  | - |
| `58391132` (1.0x) | `203794` (1.0) | `68888` (1.0) | `101612` | `93058` | 0 | muRISCV-NN |  | - |
| `28238929` (2.1x) | `211622` (1.038) | `68888` (1.0) | `101628` | `100734` | 128 | muRISCV-NN |  | - |
| `28238929` (2.1x) | `211622` (1.038) | `68888` (1.0) | `101628` | `100734` | 128 | muRISCV-NN |  | - |
| `12975623` (4.5x) | `209136` (1.026) | `68888` (1.0) | `101628` | `98200` | 128 | muRISCV-NN |  | - |
| `4613290` (12.7x) | `209136` (1.026) | `68888` (1.0) | `101628` | `98200` | 1024 | muRISCV-NN |  | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | ROM read-only | ROM code | VLEN |  Kernels    | Extensions | Auto-Vectorization |
| --------------:|-----------------:| ----------------:| -------------:| --------:| ----:|  ---------- | ---------- | -------------------|
| `3052975` (0.6x) | `342160` (0.987) | `19376` (1.0) | `279972` | `56680` | 0 | TFLM |  | - |
| `1846118` (1.0x) | `346742` (1.0) | `19376` (1.0) | `279972` | `60790` | 0 | muRISCV-NN |  | - |
| `615076` (3.0x) | `348948` (1.006) | `19376` (1.0) | `279996` | `62928` | 128 | muRISCV-NN |  | - |
| `615076` (3.0x) | `348948` (1.006) | `19376` (1.0) | `279996` | `62928` | 128 | muRISCV-NN |  | - |
| `591769` (3.1x) | `347210` (1.001) | `19376` (1.0) | `279996` | `61170` | 128 | muRISCV-NN |  | - |
| `418321` (4.4x) | `347210` (1.001) | `19376` (1.0) | `279996` | `61170` | 1024 | muRISCV-NN |  | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | ROM read-only | ROM code | VLEN |  Kernels    | Extensions | Auto-Vectorization |
| --------------:|-----------------:| ----------------:| -------------:| --------:| ----:|  ---------- | ---------- | -------------------|
| `114164825` (0.4x) | `420470` (0.948) | `134452` (1.0) | `336412` | `76374` | 0 | TFLM |  | - |
| `46651565` (1.0x) | `443730` (1.0) | `134452` (1.0) | `336420` | `98162` | 0 | muRISCV-NN |  | - |
| `19575050` (2.4x) | `452070` (1.019) | `134452` (1.0) | `336436` | `106330` | 128 | muRISCV-NN |  | - |
| `19575050` (2.4x) | `452070` (1.019) | `134452` (1.0) | `336436` | `106330` | 128 | muRISCV-NN |  | - |
| `11556606` (4.0x) | `449164` (1.012) | `134452` (1.0) | `336436` | `103396` | 128 | muRISCV-NN |  | - |
| `6770415` (6.9x) | `449164` (1.012) | `134452` (1.0) | `336436` | `103396` | 1024 | muRISCV-NN |  | - |






## Original data

Click [here](Benchmarks-2024-02-10-TFLM-LLVM.csv) to download the raw files for this benchmark.