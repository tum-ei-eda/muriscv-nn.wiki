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

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `33508602` <br>( 0.5x ) | `109102` <br>( 1.205 ) | `59508` <br>( 3.097 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `27511073` <br>( 0.6x ) | `102506` <br>( 1.133 ) | `59508` <br>( 3.097 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `13706216` <br>( 1.1x ) | `102504` <br>( 1.133 ) | `51336` <br>( 2.672 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `27505623` <br>( 0.6x ) | `102618` <br>( 1.134 ) | `59508` <br>( 3.097 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.165 ) | `59508` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `3384606` <br>( 4.6x ) | `105404` <br>( 1.165 ) | `59508` <br>( 3.097 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `9566669` <br>( 1.6x ) | `103606` <br>( 1.145 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `6682669` <br>( 2.3x ) | `103606` <br>( 1.145 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `5607715` <br>( 2.8x ) | `106776` <br>( 1.18 ) | `51336` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `3881984` <br>( 4.0x ) | `106776` <br>( 1.18 ) | `51336` <br>( 2.672 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `9565134` <br>( 1.6x ) | `104544` <br>( 1.155 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `6683403` <br>( 2.3x ) | `104544` <br>( 1.155 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `15615223` <br>( **Base** ) | `90510` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `6838468` <br>( 2.3x ) | `93734` <br>( 1.036 ) | `19212` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `5367941` <br>( 2.9x ) | `93734` <br>( 1.036 ) | `19212` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `7407276` <br>( 2.1x ) | `90216` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `3759264` <br>( 4.2x ) | `90216` <br>( 0.997 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |

#### Notes
- TVM Fallback kernels can be vectoried easily with LLVM
- Autotuning + NCHW layout + AutoVectorizer may outperform muRISCV-NN (especially for small VLENs)
- Tuned results could even be more drastically (Tuned on old TVM version and without auto-vectorizer! TODO: replace)
- Autotuned is sometimes worse than Fallback!

### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `144789099` <br>( 0.4x ) | `218266` <br>( 1.582 ) | `108420` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `112394400` <br>( 0.5x ) | `209174` <br>( 1.516 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `53701817` <br>( 1.1x ) | `212582` <br>( 1.541 ) | `92236` <br>( 1.661 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `112389724` <br>( 0.5x ) | `209256` <br>( 1.517 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `12825990` <br>( 4.6x ) | `213676` <br>( 1.549 ) | `108420` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `12825991` <br>( 4.6x ) | `213678` <br>( 1.549 ) | `108420` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `36071697` <br>( 1.6x ) | `210202` <br>( 1.524 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24311825` <br>( 2.4x ) | `210202` <br>( 1.524 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `19686220` <br>( 3.0x ) | `226232` <br>( 1.64 ) | `92236` <br>( 1.661 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `13965591` <br>( 4.2x ) | `226232` <br>( 1.64 ) | `92236` <br>( 1.661 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `36069954` <br>( 1.6x ) | `210930` <br>( 1.529 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `24309153` <br>( 2.4x ) | `210938` <br>( 1.529 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `58402822` <br>( **Base** ) | `137958` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `28255398` <br>( 2.1x ) | `141694` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `13704877` <br>( 4.3x ) | `141694` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `27976928` <br>( 2.1x ) | `138304` <br>( 1.003 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `8035106` <br>( 7.3x ) | `138304` <br>( 1.003 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3404880` <br>( 0.6x ) | `581362` <br>( 1.841 ) | `5572` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `3404880` <br>( 0.6x ) | `581362` <br>( 1.841 ) | `5572` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `2245737` <br>( 0.8x ) | `609080` <br>( 1.929 ) | `6884` <br>( 1.443 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `2245737` <br>( 0.8x ) | `609080` <br>( 1.929 ) | `6884` <br>( 1.443 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `984693` <br>( 1.9x ) | `581098` <br>( 1.84 ) | `5572` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984695` <br>( 1.9x ) | `581106` <br>( 1.84 ) | `5572` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.9x ) | `581098` <br>( 1.84 ) | `5572` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `984693` <br>( 1.9x ) | `581098` <br>( 1.84 ) | `5572` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `1280619` <br>( 1.5x ) | `600432` <br>( 1.902 ) | `6884` <br>( 1.443 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1148032` <br>( 1.6x ) | `600432` <br>( 1.902 ) | `6884` <br>( 1.443 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1280619` <br>( 1.5x ) | `600432` <br>( 1.902 ) | `6884` <br>( 1.443 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1148032` <br>( 1.6x ) | `600432` <br>( 1.902 ) | `6884` <br>( 1.443 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `1893647` <br>( **Base** ) | `315740` <br>( **Base** ) | `4772` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `662593` <br>( 2.9x ) | `316396` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `430222` <br>( 4.4x ) | `316394` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `639280` <br>( 3.0x ) | `315740` <br>( 1.0 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `465832` <br>( 4.1x ) | `315740` <br>( 1.0 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |

#### Notes
- For DNNs muRISCV-NN (Vector mode) can often outperform TVM (Fallback/Tuned) + AutoVectorizer

### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `96665970` <br>( 0.5x ) | `545172` <br>( 1.685 ) | `181032` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | - |
| `79940191` <br>( 0.6x ) | `521128` <br>( 1.611 ) | `181032` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | - |
| `42404608` <br>( 1.1x ) | `525208` <br>( 1.623 ) | `181032` <br>( 2.113 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | - |
| `79940191` <br>( 0.6x ) | `521130` <br>( 1.611 ) | `181032` <br>( 2.113 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | - |
| `11010120` <br>( 4.2x ) | `532510` <br>( 1.646 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `11010120` <br>( 4.2x ) | `532510` <br>( 1.646 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | Loop+SLP |
| `30451803` <br>( 1.5x ) | `523638` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `22700929` <br>( 2.1x ) | `523636` <br>( 1.618 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | Loop+SLP |
| `24965516` <br>( 1.9x ) | `550736` <br>( 1.702 ) | `181032` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `19204882` <br>( 2.4x ) | `550718` <br>( 1.702 ) | `181032` <br>( 2.113 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | Loop+SLP |
| `30450316` <br>( 1.5x ) | `523746` <br>( 1.619 ) | `181032` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `22698968` <br>( 2.1x ) | `523746` <br>( 1.619 ) | `181032` <br>( 2.113 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | Loop+SLP |
| `46765906` <br>( **Base** ) | `323534` <br>( **Base** ) | `85664` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | - |
| `19684202` <br>( 2.4x ) | `327720` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `14888471` <br>( 3.1x ) | `327722` <br>( 1.013 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | Loop+SLP |
| `21141100` <br>( 2.2x ) | `324316` <br>( 1.002 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |
| `10453920` <br>( 4.5x ) | `324314` <br>( 1.002 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | - |

## Original data

Click [here](Benchmarks-2024-02-11-TVM-LLVM.csv) to download the raw files for this benchmark.