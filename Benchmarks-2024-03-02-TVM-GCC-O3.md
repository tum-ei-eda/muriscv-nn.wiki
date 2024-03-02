## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)


### Toolchains


- RISC-V GCC:
  - **Scalar:** TODO: version & url
  - **Vector:** TODO: version & url
  - **Packed:** Self compiled using patches found in https://github.com/riscv-collab/riscv-gcc/pull/258 and https://github.com/riscvarchive/riscv-binutils-gdb/pull/257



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





## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -O3)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `14159792` <br>( 1.1x ) | `130854` <br>( 1.33 ) | `59536` <br>( 3.096 ) | 0 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `21330518` <br>( 0.8x ) | `103938` <br>( 1.057 ) | `59536` <br>( 3.096 ) | 0 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `12089908` <br>( 1.3x ) | `109182` <br>( 1.11 ) | `51364` <br>( 2.671 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | False | - |
| `21330425` <br>( 0.8x ) | `104668` <br>( 1.064 ) | `59536` <br>( 3.096 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | False | - |
| `14171727` <br>( 1.1x ) | `126938` <br>( 1.291 ) | `59536` <br>( 3.096 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `14171727` <br>( 1.1x ) | `126938` <br>( 1.291 ) | `59536` <br>( 3.096 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `14171727` <br>( 1.1x ) | `126938` <br>( 1.291 ) | `59536` <br>( 3.096 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `14171727` <br>( 1.1x ) | `126938` <br>( 1.291 ) | `59536` <br>( 3.096 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `14171727` <br>( 1.1x ) | `126938` <br>( 1.291 ) | `59536` <br>( 3.096 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `14171727` <br>( 1.1x ) | `126938` <br>( 1.291 ) | `59536` <br>( 3.096 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `21254917` <br>( 0.8x ) | `104078` <br>( 1.058 ) | `59536` <br>( 3.096 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `21254917` <br>( 0.8x ) | `104078` <br>( 1.058 ) | `59536` <br>( 3.096 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `21254917` <br>( 0.8x ) | `104078` <br>( 1.058 ) | `59536` <br>( 3.096 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `21254917` <br>( 0.8x ) | `104078` <br>( 1.058 ) | `59536` <br>( 3.096 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `21254917` <br>( 0.8x ) | `104078` <br>( 1.058 ) | `59536` <br>( 3.096 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `21254917` <br>( 0.8x ) | `104078` <br>( 1.058 ) | `59536` <br>( 3.096 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `12077116` <br>( 1.3x ) | `108976` <br>( 1.108 ) | `51364` <br>( 2.671 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `12077116` <br>( 1.3x ) | `108976` <br>( 1.108 ) | `51364` <br>( 2.671 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `12077116` <br>( 1.3x ) | `108976` <br>( 1.108 ) | `51364` <br>( 2.671 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `12077116` <br>( 1.3x ) | `108976` <br>( 1.108 ) | `51364` <br>( 2.671 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `12077116` <br>( 1.3x ) | `108976` <br>( 1.108 ) | `51364` <br>( 2.671 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `12077116` <br>( 1.3x ) | `108976` <br>( 1.108 ) | `51364` <br>( 2.671 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `21254824` <br>( 0.8x ) | `104808` <br>( 1.066 ) | `59536` <br>( 3.096 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `21254824` <br>( 0.8x ) | `104808` <br>( 1.066 ) | `59536` <br>( 3.096 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `21254824` <br>( 0.8x ) | `104808` <br>( 1.066 ) | `59536` <br>( 3.096 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `21254824` <br>( 0.8x ) | `104808` <br>( 1.066 ) | `59536` <br>( 3.096 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `21254824` <br>( 0.8x ) | `104808` <br>( 1.066 ) | `59536` <br>( 3.096 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `21254824` <br>( 0.8x ) | `104808` <br>( 1.066 ) | `59536` <br>( 3.096 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `11149680` <br>( 1.5x ) | `135396` <br>( 1.377 ) | `59484` <br>( 3.093 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | False | - |
| `18735452` <br>( 0.9x ) | `116534` <br>( 1.185 ) | `59484` <br>( 3.093 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | False | - |
| `9203054` <br>( 1.8x ) | `120208` <br>( 1.222 ) | `51312` <br>( 2.668 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | False | - |
| `18735265` <br>( 0.9x ) | `116930` <br>( 1.189 ) | `59484` <br>( 3.093 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | False | - |
| `16179752` <br>( **Base** ) | `98360` <br>( **Base** ) | `19232` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `16179757` <br>( 1.0x ) | `98368` <br>( 1.0 ) | `19232` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16179756` <br>( 1.0x ) | `98364` <br>( 1.0 ) | `19232` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16179755` <br>( 1.0x ) | `98362` <br>( 1.0 ) | `19232` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16179756` <br>( 1.0x ) | `98368` <br>( 1.0 ) | `19232` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16179754` <br>( 1.0x ) | `98366` <br>( 1.0 ) | `19232` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16179757` <br>( 1.0x ) | `98370` <br>( 1.0 ) | `19232` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `8541878` <br>( 1.9x ) | `99328` <br>( 1.01 ) | `23696` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `6582869` <br>( 2.5x ) | `99334` <br>( 1.01 ) | `23696` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `5388368` <br>( 3.0x ) | `99332` <br>( 1.01 ) | `23696` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `5350776` <br>( 3.0x ) | `99328` <br>( 1.01 ) | `23696` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `5354165` <br>( 3.0x ) | `99334` <br>( 1.01 ) | `23696` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `5357556` <br>( 3.0x ) | `99330` <br>( 1.01 ) | `23696` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `12852236` <br>( 1.3x ) | `105552` <br>( 1.073 ) | `19180` <br>( 0.997 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | False | - |
| `6850935` <br>( 2.4x ) | `110864` <br>( 1.127 ) | `20332` <br>( 1.057 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | False | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `57356214` <br>( 1.0x ) | `230148` <br>( 1.614 ) | `108448` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `82358098` <br>( 0.7x ) | `211682` <br>( 1.485 ) | `108448` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `51156664` <br>( 1.1x ) | `220824` <br>( 1.549 ) | `92264` <br>( 1.661 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | False | - |
| `82357968` <br>( 0.7x ) | `212250` <br>( 1.489 ) | `108448` <br>( 1.953 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | False | - |
| `57342451` <br>( 1.0x ) | `228600` <br>( 1.603 ) | `108448` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `57342451` <br>( 1.0x ) | `228600` <br>( 1.603 ) | `108448` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `57342451` <br>( 1.0x ) | `228600` <br>( 1.603 ) | `108448` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `57342451` <br>( 1.0x ) | `228600` <br>( 1.603 ) | `108448` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `57342451` <br>( 1.0x ) | `228600` <br>( 1.603 ) | `108448` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `57342451` <br>( 1.0x ) | `228600` <br>( 1.603 ) | `108448` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `82389436` <br>( 0.7x ) | `212386` <br>( 1.489 ) | `108448` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `82389436` <br>( 0.7x ) | `212386` <br>( 1.489 ) | `108448` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `82389436` <br>( 0.7x ) | `212386` <br>( 1.489 ) | `108448` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `82389436` <br>( 0.7x ) | `212386` <br>( 1.489 ) | `108448` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `82389436` <br>( 0.7x ) | `212386` <br>( 1.489 ) | `108448` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `82389436` <br>( 0.7x ) | `212386` <br>( 1.489 ) | `108448` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `51192655` <br>( 1.1x ) | `221222` <br>( 1.551 ) | `92264` <br>( 1.661 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `51192655` <br>( 1.1x ) | `221222` <br>( 1.551 ) | `92264` <br>( 1.661 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `51192655` <br>( 1.1x ) | `221222` <br>( 1.551 ) | `92264` <br>( 1.661 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `51192655` <br>( 1.1x ) | `221222` <br>( 1.551 ) | `92264` <br>( 1.661 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `51192655` <br>( 1.1x ) | `221222` <br>( 1.551 ) | `92264` <br>( 1.661 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `51192655` <br>( 1.1x ) | `221222` <br>( 1.551 ) | `92264` <br>( 1.661 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `82389306` <br>( 0.7x ) | `212954` <br>( 1.493 ) | `108448` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `82389306` <br>( 0.7x ) | `212954` <br>( 1.493 ) | `108448` <br>( 1.953 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `82389306` <br>( 0.7x ) | `212952` <br>( 1.493 ) | `108448` <br>( 1.953 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `82389306` <br>( 0.7x ) | `212954` <br>( 1.493 ) | `108448` <br>( 1.953 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `82389306` <br>( 0.7x ) | `212954` <br>( 1.493 ) | `108448` <br>( 1.953 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `82389306` <br>( 0.7x ) | `212952` <br>( 1.493 ) | `108448` <br>( 1.953 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `43550530` <br>( 1.3x ) | `237924` <br>( 1.669 ) | `108396` <br>( 1.952 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | False | - |
| `71935976` <br>( 0.8x ) | `223908` <br>( 1.57 ) | `108396` <br>( 1.952 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | False | - |
| `38324442` <br>( 1.4x ) | `231866` <br>( 1.626 ) | `92212` <br>( 1.66 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | False | - |
| `71935773` <br>( 0.8x ) | `224212` <br>( 1.572 ) | `108396` <br>( 1.952 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | False | - |
| `54531190` <br>( **Base** ) | `142592` <br>( **Base** ) | `55536` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `54649851` <br>( 1.0x ) | `142620` <br>( 1.0 ) | `55536` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `54649849` <br>( 1.0x ) | `142616` <br>( 1.0 ) | `55536` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `54649852` <br>( 1.0x ) | `142622` <br>( 1.0 ) | `55536` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `54649852` <br>( 1.0x ) | `142624` <br>( 1.0 ) | `55536` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `54649851` <br>( 1.0x ) | `142622` <br>( 1.0 ) | `55536` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `54649847` <br>( 1.0x ) | `142614` <br>( 1.0 ) | `55536` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `28551125` <br>( 1.9x ) | `147670` <br>( 1.036 ) | `55536` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `17915049` <br>( 3.0x ) | `147670` <br>( 1.036 ) | `55536` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `13131542` <br>( 4.2x ) | `147676` <br>( 1.036 ) | `55536` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `10797812` <br>( 5.1x ) | `147670` <br>( 1.036 ) | `55536` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `8769058` <br>( 6.2x ) | `147672` <br>( 1.036 ) | `55536` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `8218708` <br>( 6.6x ) | `147668` <br>( 1.036 ) | `55536` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `41653954` <br>( 1.3x ) | `151988` <br>( 1.066 ) | `55484` <br>( 0.999 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | False | - |
| `26980731` <br>( 2.0x ) | `159654` <br>( 1.12 ) | `55484` <br>( 0.999 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | False | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1633090` <br>( 1.0x ) | `586984` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 0 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `1633090` <br>( 1.0x ) | `586984` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 0 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | False | - |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | False | - |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `1633092` <br>( 1.0x ) | `587056` <br>( 1.862 ) | `5580` <br>( 1.167 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `3274393` <br>( 0.5x ) | `637428` <br>( 2.022 ) | `6892` <br>( 1.442 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `1374563` <br>( 1.2x ) | `598946` <br>( 1.899 ) | `5528` <br>( 1.156 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | False | - |
| `1374563` <br>( 1.2x ) | `598946` <br>( 1.899 ) | `5528` <br>( 1.156 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | False | - |
| `2347893` <br>( 0.7x ) | `634578` <br>( 2.012 ) | `6840` <br>( 1.431 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | False | - |
| `2347893` <br>( 0.7x ) | `634578` <br>( 2.012 ) | `6840` <br>( 1.431 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | False | - |
| `1680471` <br>( **Base** ) | `315320` <br>( **Base** ) | `4780` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `1679524` <br>( 1.0x ) | `315442` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1679524` <br>( 1.0x ) | `315442` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1679524` <br>( 1.0x ) | `315440` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1679524` <br>( 1.0x ) | `315442` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1679524` <br>( 1.0x ) | `315440` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1679524` <br>( 1.0x ) | `315442` <br>( 1.0 ) | `4780` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `995973` <br>( 1.7x ) | `316664` <br>( 1.004 ) | `4780` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `716541` <br>( 2.3x ) | `316664` <br>( 1.004 ) | `4780` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `576825` <br>( 2.9x ) | `316664` <br>( 1.004 ) | `4780` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `507483` <br>( 3.3x ) | `316664` <br>( 1.004 ) | `4780` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `502193` <br>( 3.3x ) | `316664` <br>( 1.004 ) | `4780` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `501178` <br>( 3.4x ) | `316664` <br>( 1.004 ) | `4780` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `1404579` <br>( 1.2x ) | `327536` <br>( 1.039 ) | `4728` <br>( 0.989 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | False | - |
| `919928` <br>( 1.8x ) | `327826` <br>( 1.04 ) | `4728` <br>( 0.989 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | False | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `41732018` <br>( 1.1x ) | `599252` <br>( 1.809 ) | `181056` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | False | - |
| `60680199` <br>( 0.8x ) | `528924` <br>( 1.597 ) | `181056` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | False | - |
| `38453049` <br>( 1.2x ) | `541178` <br>( 1.634 ) | `181056` <br>( 2.113 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | False | - |
| `60680201` <br>( 0.8x ) | `528930` <br>( 1.597 ) | `181056` <br>( 2.113 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | False | - |
| `41660476` <br>( 1.1x ) | `583078` <br>( 1.76 ) | `181056` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `41660476` <br>( 1.1x ) | `583078` <br>( 1.76 ) | `181056` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `41660476` <br>( 1.1x ) | `583078` <br>( 1.76 ) | `181056` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `41660476` <br>( 1.1x ) | `583078` <br>( 1.76 ) | `181056` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `41660476` <br>( 1.1x ) | `583078` <br>( 1.76 ) | `181056` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `41660476` <br>( 1.1x ) | `583078` <br>( 1.76 ) | `181056` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `60377273` <br>( 0.8x ) | `530488` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `60377273` <br>( 0.8x ) | `530488` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `60377273` <br>( 0.8x ) | `530488` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `60377273` <br>( 0.8x ) | `530488` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `60377273` <br>( 0.8x ) | `530488` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `60377273` <br>( 0.8x ) | `530488` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | False | Loop+SLP |
| `38347136` <br>( 1.2x ) | `541590` <br>( 1.635 ) | `181056` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `38347136` <br>( 1.2x ) | `541590` <br>( 1.635 ) | `181056` <br>( 2.113 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `38347136` <br>( 1.2x ) | `541590` <br>( 1.635 ) | `181056` <br>( 2.113 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `38347136` <br>( 1.2x ) | `541590` <br>( 1.635 ) | `181056` <br>( 2.113 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `38347136` <br>( 1.2x ) | `541590` <br>( 1.635 ) | `181056` <br>( 2.113 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `38347136` <br>( 1.2x ) | `541590` <br>( 1.635 ) | `181056` <br>( 2.113 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `60377275` <br>( 0.8x ) | `530494` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `60377275` <br>( 0.8x ) | `530494` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `60377275` <br>( 0.8x ) | `530494` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `60377275` <br>( 0.8x ) | `530494` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `60377275` <br>( 0.8x ) | `530494` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `60377275` <br>( 0.8x ) | `530494` <br>( 1.602 ) | `181056` <br>( 2.113 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | False | Loop+SLP |
| `32953509` <br>( 1.4x ) | `587074` <br>( 1.772 ) | `181004` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GCP | False | - |
| `53858843` <br>( 0.9x ) | `542028` <br>( 1.636 ) | `181004` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GCP | False | - |
| `31028974` <br>( 1.5x ) | `549582` <br>( 1.659 ) | `181004` <br>( 2.113 ) | 0 |  NCHW | TVM | Autotuned | RV32GCP | False | - |
| `53858845` <br>( 0.9x ) | `542034` <br>( 1.636 ) | `181004` <br>( 2.113 ) | 0 |  NHWC | TVM | Autotuned | RV32GCP | False | - |
| `46437125` <br>( **Base** ) | `331226` <br>( **Base** ) | `85680` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | False | - |
| `46437128` <br>( 1.0x ) | `331238` <br>( 1.0 ) | `85680` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `46437129` <br>( 1.0x ) | `331240` <br>( 1.0 ) | `85680` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `46437129` <br>( 1.0x ) | `331248` <br>( 1.0 ) | `85680` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `46437126` <br>( 1.0x ) | `331230` <br>( 1.0 ) | `85680` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `46437130` <br>( 1.0x ) | `331248` <br>( 1.0 ) | `85680` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `46437125` <br>( 1.0x ) | `331226` <br>( 1.0 ) | `85680` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `23682505` <br>( 2.0x ) | `332332` <br>( 1.003 ) | `85680` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `17563370` <br>( 2.6x ) | `332334` <br>( 1.003 ) | `85680` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `15240726` <br>( 3.0x ) | `332326` <br>( 1.003 ) | `85680` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `14181514` <br>( 3.3x ) | `332340` <br>( 1.003 ) | `85680` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `14097076` <br>( 3.3x ) | `332344` <br>( 1.003 ) | `85680` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `14100464` <br>( 3.3x ) | `332336` <br>( 1.003 ) | `85680` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | False | - |
| `36688655` <br>( 1.3x ) | `338064` <br>( 1.021 ) | `85628` <br>( 0.999 ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GCP | False | - |
| `19166446` <br>( 2.4x ) | `343506` <br>( 1.037 ) | `85628` <br>( 0.999 ) | 0 |  NHWC | muRISCV-NN | Packed | RV32GCP | False | - |







## Original data

Click [here](Benchmarks-2024-03-02-TVM-GCC-O3.csv) to download the raw files for this benchmark.