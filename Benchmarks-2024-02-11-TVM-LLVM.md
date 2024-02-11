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
| `33508602` (1.0x) | `109102` (1.0) | `59508` (1.0) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `27511073` (1.2x) | `102506` (0.94) | `59508` (1.0) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `13706216` (2.4x) | `102504` (0.94) | `51336` (0.863) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `27505623` (1.2x) | `102618` (0.941) | `59508` (1.0) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `33508556` (1.0x) | `109098` (1.0) | `59508` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `3384606` (9.9x) | `105404` (0.966) | `59508` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `33508556` (1.0x) | `109098` (1.0) | `59508` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `3384606` (9.9x) | `105404` (0.966) | `59508` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `27511073` (1.2x) | `102506` (0.94) | `59508` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `9566669` (3.5x) | `103606` (0.95) | `59508` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `27511073` (1.2x) | `102506` (0.94) | `59508` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `6682669` (5.0x) | `103606` (0.95) | `59508` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `13706216` (2.4x) | `102504` (0.94) | `51336` (0.863) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `5607715` (6.0x) | `106776` (0.979) | `51336` (0.863) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `13706216` (2.4x) | `102504` (0.94) | `51336` (0.863) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `3881984` (8.6x) | `106776` (0.979) | `51336` (0.863) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `27505623` (1.2x) | `102618` (0.941) | `59508` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `9565134` (3.5x) | `104544` (0.958) | `59508` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `27505623` (1.2x) | `102618` (0.941) | `59508` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `6683403` (5.0x) | `104544` (0.958) | `59508` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `15615223` (2.1x) | `90510` (0.83) | `19212` (0.323) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `15615202` (2.1x) | `90930` (0.833) | `19212` (0.323) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `6838468` (4.9x) | `93734` (0.859) | `19212` (0.323) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `15615202` (2.1x) | `90930` (0.833) | `19212` (0.323) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `5367941` (6.2x) | `93734` (0.859) | `19212` (0.323) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `7407276` (4.5x) | `90216` (0.827) | `23676` (0.398) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `7315007` (4.6x) | `91160` (0.836) | `23676` (0.398) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `3759264` (8.9x) | `90216` (0.827) | `23676` (0.398) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `3670164` (9.1x) | `91160` (0.836) | `23676` (0.398) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `144789096` (1.0x) | `218256` (1.0) | `108420` (1.0) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `112394402` (1.3x) | `209182` (0.958) | `108420` (1.0) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `53701817` (2.7x) | `212582` (0.974) | `92236` (0.851) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `112389726` (1.3x) | `209264` (0.959) | `108420` (1.0) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `144789053` (1.0x) | `218262` (1.0) | `108420` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `12825991` (11.3x) | `213678` (0.979) | `108420` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `144789050` (1.0x) | `218252` (1.0) | `108420` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `12825991` (11.3x) | `213678` (0.979) | `108420` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `112394402` (1.3x) | `209182` (0.958) | `108420` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `36071697` (4.0x) | `210202` (0.963) | `108420` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `112394402` (1.3x) | `209182` (0.958) | `108420` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `24311825` (6.0x) | `210202` (0.963) | `108420` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `53671103` (2.7x) | `212572` (0.974) | `92236` (0.851) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `19686221` (7.4x) | `226234` (1.037) | `92236` (0.851) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `53671102` (2.7x) | `212570` (0.974) | `92236` (0.851) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `13965592` (10.4x) | `226234` (1.037) | `92236` (0.851) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `112389724` (1.3x) | `209256` (0.959) | `108420` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `36069954` (4.0x) | `210930` (0.966) | `108420` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `112389726` (1.3x) | `209264` (0.959) | `108420` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `24309153` (6.0x) | `210938` (0.966) | `108420` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `58402822` (2.5x) | `137958` (0.632) | `55516` (0.512) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `58413082` (2.5x) | `138616` (0.635) | `55516` (0.512) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `28255398` (5.1x) | `141694` (0.649) | `55516` (0.512) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `58413082` (2.5x) | `138616` (0.635) | `55516` (0.512) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `13704877` (10.6x) | `141694` (0.649) | `55516` (0.512) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `27976928` (5.2x) | `138304` (0.634) | `55516` (0.512) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `27985901` (5.2x) | `139212` (0.638) | `55516` (0.512) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `8035106` (18.0x) | `138304` (0.634) | `55516` (0.512) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `8047248` (18.0x) | `139212` (0.638) | `55516` (0.512) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `3404882` (1.0x) | `581370` (1.0) | `5572` (1.0) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `3404880` (1.0x) | `581362` (1.0) | `5572` (1.0) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `2245737` (1.5x) | `609080` (1.048) | `6884` (1.235) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `2245737` (1.5x) | `609080` (1.048) | `6884` (1.235) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `3404880` (1.0x) | `581362` (1.0) | `5572` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `984693` (3.5x) | `581098` (1.0) | `5572` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `3404880` (1.0x) | `581362` (1.0) | `5572` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `984695` (3.5x) | `581106` (1.0) | `5572` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `3404880` (1.0x) | `581362` (1.0) | `5572` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `984693` (3.5x) | `581098` (1.0) | `5572` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `3404882` (1.0x) | `581370` (1.0) | `5572` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `984695` (3.5x) | `581106` (1.0) | `5572` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `2245737` (1.5x) | `609080` (1.048) | `6884` (1.235) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `1280619` (2.7x) | `600432` (1.033) | `6884` (1.235) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `2245737` (1.5x) | `609080` (1.048) | `6884` (1.235) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `1148032` (3.0x) | `600432` (1.033) | `6884` (1.235) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `2245737` (1.5x) | `609080` (1.048) | `6884` (1.235) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `1280619` (2.7x) | `600432` (1.033) | `6884` (1.235) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `2245737` (1.5x) | `609080` (1.048) | `6884` (1.235) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `1148032` (3.0x) | `600432` (1.033) | `6884` (1.235) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `1893647` (1.8x) | `315740` (0.543) | `4772` (0.856) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `1893656` (1.8x) | `316074` (0.544) | `4772` (0.856) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `662593` (5.1x) | `316392` (0.544) | `4772` (0.856) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `1893654` (1.8x) | `316070` (0.544) | `4772` (0.856) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `430221` (7.9x) | `316392` (0.544) | `4772` (0.856) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `639279` (5.3x) | `315738` (0.543) | `4772` (0.856) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `639279` (5.3x) | `315826` (0.543) | `4772` (0.856) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `465830` (7.3x) | `315736` (0.543) | `4772` (0.856) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `465832` (7.3x) | `315828` (0.543) | `4772` (0.856) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | -------------------|
| `96665969` (1.0x) | `545170` (1.0) | `181032` (1.0) | 0 |  NCHW | TVM | Fallback | RV32GC |  |
| `79940191` (1.2x) | `521128` (0.956) | `181032` (1.0) | 0 |  NHWC | TVM | Fallback | RV32GC |  |
| `42404607` (2.3x) | `525216` (0.964) | `181032` (1.0) | 0 |  NCHW | TVM | Autotuned | RV32GC |  |
| `79940189` (1.2x) | `521126` (0.956) | `181032` (1.0) | 0 |  NHWC | TVM | Autotuned | RV32GC |  |
| `96645816` (1.0x) | `544960` (1.0) | `181032` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `11010120` (8.8x) | `532510` (0.977) | `181032` (1.0) | 128 |  NCHW | TVM | Fallback | RV32GCV |  |
| `96645814` (1.0x) | `544956` (1.0) | `181032` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `11010122` (8.8x) | `532512` (0.977) | `181032` (1.0) | 1024 |  NCHW | TVM | Fallback | RV32GCV |  |
| `79940189` (1.2x) | `521126` (0.956) | `181032` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `30451801` (3.2x) | `523638` (0.961) | `181032` (1.0) | 128 |  NHWC | TVM | Fallback | RV32GCV |  |
| `79940189` (1.2x) | `521128` (0.956) | `181032` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `22700929` (4.3x) | `523636` (0.961) | `181032` (1.0) | 1024 |  NHWC | TVM | Fallback | RV32GCV |  |
| `42404608` (2.3x) | `525220` (0.964) | `181032` (1.0) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `24965511` (3.9x) | `550728` (1.011) | `181032` (1.0) | 128 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `42404612` (2.3x) | `525224` (0.964) | `181032` (1.0) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `19204883` (5.0x) | `550730` (1.011) | `181032` (1.0) | 1024 |  NCHW | TVM | Autotuned | RV32GCV |  |
| `79940190` (1.2x) | `521128` (0.956) | `181032` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `30450316` (3.2x) | `523746` (0.961) | `181032` (1.0) | 128 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `79940191` (1.2x) | `521130` (0.956) | `181032` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `22698968` (4.3x) | `523746` (0.961) | `181032` (1.0) | 1024 |  NHWC | TVM | Autotuned | RV32GCV |  |
| `46765905` (2.1x) | `323528` (0.594) | `85664` (0.473) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC |  |
| `46760738` (2.1x) | `324920` (0.596) | `85664` (0.473) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `19684202` (4.9x) | `327722` (0.601) | `85664` (0.473) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `46760737` (2.1x) | `324916` (0.596) | `85664` (0.473) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `14888471` (6.5x) | `327722` (0.601) | `85664` (0.473) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV |  |
| `21141100` (4.6x) | `324316` (0.595) | `85664` (0.473) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `21135824` (4.6x) | `325244` (0.597) | `85664` (0.473) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `10453920` (9.2x) | `324314` (0.595) | `85664` (0.473) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |
| `10452033` (9.2x) | `325244` (0.597) | `85664` (0.473) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV |  |






## Original data

Click [here](Benchmarks-2024-02-11-TVM-LLVM.csv) to download the raw files for this benchmark.