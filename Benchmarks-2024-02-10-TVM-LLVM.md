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


- TVM :  Nightly Pre-Build 


- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes




## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | ROM read-only | ROM code | VLEN |  Layout |  Kernels    | Extensions | Auto-Vectorization |
| --------------:|-----------------:| ----------------:| -------------:| --------:| ----:|  ------ |  ---------- | ---------- | -------------------|
| `33508602` (0.5x) | `109102` (1.205) | `59508` (3.097) | `55420` | `52434` | 0 |  NCHW | TVM |  | - |
| `27511073` (0.6x) | `102506` (1.133) | `59508` (3.097) | `55420` | `45886` | 0 |  NHWC | TVM |  | - |
| `13706216` (1.1x) | `102504` (1.133) | `51336` (2.672) | `55420` | `45824` | 0 |  NCHW | TVM |  | - |
| `27505623` (0.6x) | `102618` (1.134) | `59508` (3.097) | `55420` | `46006` | 0 |  NHWC | TVM |  | - |
| `15615223` (1.0x) | `90510` (1.0) | `19212` (1.0) | `35708` | `53154` | 0 |  NHWC | muRISCV-NN |  | - |
| `6833367` (2.3x) | `93568` (1.034) | `19212` (1.0) | `35852` | `55996` | 128 |  NHWC | muRISCV-NN |  | - |
| `6833367` (2.3x) | `93568` (1.034) | `19212` (1.0) | `35852` | `55996` | 128 |  NHWC | muRISCV-NN |  | - |
| `4621798` (3.4x) | `90570` (1.001) | `23676` (1.232) | `35852` | `52990` | 128 |  NHWC | muRISCV-NN |  | - |
| `2931771` (5.3x) | `90570` (1.001) | `23676` (1.232) | `35852` | `52990` | 1024 |  NHWC | muRISCV-NN |  | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | ROM read-only | ROM code | VLEN |  Layout |  Kernels    | Extensions | Auto-Vectorization |
| --------------:|-----------------:| ----------------:| -------------:| --------:| ----:|  ------ |  ---------- | ---------- | -------------------|
| `144789097` (0.4x) | `218258` (1.582) | `108420` (1.953) | `162364` | `54646` | 0 |  NCHW | TVM |  | - |
| `112394402` (0.5x) | `209182` (1.516) | `108420` (1.953) | `162364` | `45558` | 0 |  NHWC | TVM |  | - |
| `53701816` (1.1x) | `212580` (1.541) | `92236` (1.661) | `162364` | `48832` | 0 |  NCHW | TVM |  | - |
| `112389724` (0.5x) | `209256` (1.517) | `108420` (1.953) | `162364` | `45644` | 0 |  NHWC | TVM |  | - |
| `58402822` (1.0x) | `137958` (1.0) | `55516` (1.0) | `86252` | `50122` | 0 |  NHWC | muRISCV-NN |  | - |
| `28255434` (2.1x) | `141560` (1.026) | `55516` (1.0) | `86588` | `53316` | 128 |  NHWC | muRISCV-NN |  | - |
| `28255434` (2.1x) | `141560` (1.026) | `55516` (1.0) | `86588` | `53316` | 128 |  NHWC | muRISCV-NN |  | - |
| `12998657` (4.5x) | `138662` (1.005) | `55516` (1.0) | `86588` | `50402` | 128 |  NHWC | muRISCV-NN |  | - |
| `4636324` (12.6x) | `138662` (1.005) | `55516` (1.0) | `86588` | `50402` | 1024 |  NHWC | muRISCV-NN |  | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | ROM read-only | ROM code | VLEN |  Layout |  Kernels    | Extensions | Auto-Vectorization |
| --------------:|-----------------:| ----------------:| -------------:| --------:| ----:|  ------ |  ---------- | ---------- | -------------------|
| `3404882` (0.6x) | `581370` (1.841) | `5572` (1.168) | `537196` | `42994` | 0 |  NCHW | TVM |  | - |
| `3404880` (0.6x) | `581362` (1.841) | `5572` (1.168) | `537196` | `42990` | 0 |  NHWC | TVM |  | - |
| `2245737` (0.8x) | `609080` (1.929) | `6884` (1.443) | `537196` | `70716` | 0 |  NCHW | TVM |  | - |
| `2245737` (0.8x) | `609080` (1.929) | `6884` (1.443) | `537196` | `70716` | 0 |  NHWC | TVM |  | - |
| `1893648` (1.0x) | `315742` (1.0) | `4772` (1.0) | `273004` | `41682` | 0 |  NHWC | muRISCV-NN |  | - |
| `662593` (2.9x) | `316304` (1.002) | `4772` (1.0) | `273132` | `42116` | 128 |  NHWC | muRISCV-NN |  | - |
| `662593` (2.9x) | `316304` (1.002) | `4772` (1.0) | `273132` | `42116` | 128 |  NHWC | muRISCV-NN |  | - |
| `639279` (3.0x) | `315738` (1.0) | `4772` (1.0) | `273132` | `41554` | 128 |  NHWC | muRISCV-NN |  | - |
| `465832` (4.1x) | `315740` (1.0) | `4772` (1.0) | `273132` | `41556` | 1024 |  NHWC | muRISCV-NN |  | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | ROM read-only | ROM code | VLEN |  Layout |  Kernels    | Extensions | Auto-Vectorization |
| --------------:|-----------------:| ----------------:| -------------:| --------:| ----:|  ------ |  ---------- | ---------- | -------------------|
| `96665970` (0.5x) | `545172` (1.685) | `181032` (2.113) | `462140` | `80932` | 0 |  NCHW | TVM |  | - |
| `79940190` (0.6x) | `521128` (1.611) | `181032` (2.113) | `462140` | `56988` | 0 |  NHWC | TVM |  | - |
| `42404606` (1.1x) | `525206` (1.623) | `181032` (2.113) | `462140` | `60766` | 0 |  NCHW | TVM |  | - |
| `79940192` (0.6x) | `521130` (1.611) | `181032` (2.113) | `462140` | `56990` | 0 |  NHWC | TVM |  | - |
| `46765904` (1.0x) | `323526` (1.0) | `85664` (1.0) | `264988` | `56442` | 0 |  NHWC | muRISCV-NN |  | - |
| `19684293` (2.4x) | `327580` (1.013) | `85664` (1.0) | `265532` | `59880` | 128 |  NHWC | muRISCV-NN |  | - |
| `19684293` (2.4x) | `327578` (1.013) | `85664` (1.0) | `265532` | `59878` | 128 |  NHWC | muRISCV-NN |  | - |
| `11670867` (4.0x) | `324668` (1.004) | `85664` (1.0) | `265532` | `56960` | 128 |  NHWC | muRISCV-NN |  | - |
| `6884676` (6.8x) | `324670` (1.004) | `85664` (1.0) | `265532` | `56962` | 1024 |  NHWC | muRISCV-NN |  | - |






## Original data

Click [here](Benchmarks-2024-02-10-TVM-LLVM.csv) to download the raw files for this benchmark.