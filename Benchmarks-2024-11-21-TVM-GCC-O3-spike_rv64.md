## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)
  - Spike : `0bc176b3fca43560b9e8586cdbc41cfde073e17a`
  - Spike PK : `7e9b671c0415dfd7b562ac934feb9380075d4aa2`


### Toolchains


- RISC-V GCC:
  - **Scalar:** `riscv32-unknown-elf-gcc (gc891d8dc23e) 13.2.0`
  - **Vector:** `riscv32-unknown-elf-gcc (gc891d8dc23e) 13.2.0`
  - **Packed:** Self compiled using patches found in https://github.com/riscv-collab/riscv-gcc/pull/258 and https://github.com/riscvarchive/riscv-binutils-gdb/pull/257



### Models


- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

- TODO: others!

### Frameworks

- MLonMCU : `develop`


- TVM : ` Nightly Pre-Build `



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -O3, Target: spike_rv64 )



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `16456858` <br>( 1.0x ) | `122452` <br>( 1.333 ) | `61320` <br>( 2.91 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `20718962` <br>( 0.8x ) | `97860` <br>( 1.065 ) | `61320` <br>( 2.91 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `16468875` <br>( 1.0x ) | `119580` <br>( 1.302 ) | `61320` <br>( 2.91 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `16468875` <br>( 1.0x ) | `119580` <br>( 1.302 ) | `61320` <br>( 2.91 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `16468875` <br>( 1.0x ) | `119580` <br>( 1.302 ) | `61320` <br>( 2.91 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `16468875` <br>( 1.0x ) | `119580` <br>( 1.302 ) | `61320` <br>( 2.91 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `16468875` <br>( 1.0x ) | `119580` <br>( 1.302 ) | `61320` <br>( 2.91 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `16468875` <br>( 1.0x ) | `119580` <br>( 1.302 ) | `61320` <br>( 2.91 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `20449191` <br>( 0.8x ) | `100150` <br>( 1.09 ) | `61320` <br>( 2.91 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `20449191` <br>( 0.8x ) | `100150` <br>( 1.09 ) | `61320` <br>( 2.91 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `20449191` <br>( 0.8x ) | `100150` <br>( 1.09 ) | `61320` <br>( 2.91 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `20449191` <br>( 0.8x ) | `100150` <br>( 1.09 ) | `61320` <br>( 2.91 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `20449191` <br>( 0.8x ) | `100150` <br>( 1.09 ) | `61320` <br>( 2.91 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `20449191` <br>( 0.8x ) | `100150` <br>( 1.09 ) | `61320` <br>( 2.91 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `16500409` <br>( **Base** ) | `91868` <br>( **Base** ) | `21072` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `16071301` <br>( 1.0x ) | `88250` <br>( 0.961 ) | `25536` <br>( 1.212 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `16500409` <br>( 1.0x ) | `91790` <br>( 0.999 ) | `21072` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `16500409` <br>( 1.0x ) | `91786` <br>( 0.999 ) | `21072` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `16500411` <br>( 1.0x ) | `91790` <br>( 0.999 ) | `21072` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `16500409` <br>( 1.0x ) | `91784` <br>( 0.999 ) | `21072` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `16500412` <br>( 1.0x ) | `91796` <br>( 0.999 ) | `21072` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `16500410` <br>( 1.0x ) | `91794` <br>( 0.999 ) | `21072` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `8507823` <br>( 1.9x ) | `93234` <br>( 1.015 ) | `25536` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `6547708` <br>( 2.5x ) | `93238` <br>( 1.015 ) | `25536` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5384783` <br>( 3.1x ) | `93232` <br>( 1.015 ) | `25536` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5348968` <br>( 3.1x ) | `93232` <br>( 1.015 ) | `25536` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5348967` <br>( 3.1x ) | `93234` <br>( 1.015 ) | `25536` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5350835` <br>( 3.1x ) | `93236` <br>( 1.015 ) | `25536` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `16071300` <br>( 1.0x ) | `88176` <br>( 0.96 ) | `25536` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16071304` <br>( 1.0x ) | `88180` <br>( 0.96 ) | `25536` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16071301` <br>( 1.0x ) | `88176` <br>( 0.96 ) | `25536` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16071302` <br>( 1.0x ) | `88180` <br>( 0.96 ) | `25536` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16071302` <br>( 1.0x ) | `88178` <br>( 0.96 ) | `25536` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16071302` <br>( 1.0x ) | `88182` <br>( 0.96 ) | `25536` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `72452728` <br>( 0.8x ) | `225518` <br>( 1.664 ) | `110232` <br>( 1.921 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `94692493` <br>( 0.6x ) | `206542` <br>( 1.524 ) | `110232` <br>( 1.921 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `72364024` <br>( 0.8x ) | `225344` <br>( 1.663 ) | `110232` <br>( 1.921 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `72364024` <br>( 0.8x ) | `225344` <br>( 1.663 ) | `110232` <br>( 1.921 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `72364024` <br>( 0.8x ) | `225344` <br>( 1.663 ) | `110232` <br>( 1.921 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `72364024` <br>( 0.8x ) | `225344` <br>( 1.663 ) | `110232` <br>( 1.921 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `72364024` <br>( 0.8x ) | `225344` <br>( 1.663 ) | `110232` <br>( 1.921 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `72364024` <br>( 0.8x ) | `225344` <br>( 1.663 ) | `110232` <br>( 1.921 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `94666669` <br>( 0.6x ) | `206998` <br>( 1.527 ) | `110232` <br>( 1.921 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `94666669` <br>( 0.6x ) | `206998` <br>( 1.527 ) | `110232` <br>( 1.921 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `94666669` <br>( 0.6x ) | `206998` <br>( 1.527 ) | `110232` <br>( 1.921 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `94666669` <br>( 0.6x ) | `206998` <br>( 1.527 ) | `110232` <br>( 1.921 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `94666669` <br>( 0.6x ) | `206998` <br>( 1.527 ) | `110232` <br>( 1.921 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `94666669` <br>( 0.6x ) | `206998` <br>( 1.527 ) | `110232` <br>( 1.921 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `54373659` <br>( **Base** ) | `135538` <br>( **Base** ) | `57376` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `71902504` <br>( 0.8x ) | `134766` <br>( 0.994 ) | `57376` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `54346238` <br>( 1.0x ) | `135486` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `54346238` <br>( 1.0x ) | `135486` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `54346237` <br>( 1.0x ) | `135482` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `54346241` <br>( 1.0x ) | `135492` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `54346239` <br>( 1.0x ) | `135488` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `54346234` <br>( 1.0x ) | `135476` <br>( 1.0 ) | `57376` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `27965620` <br>( 1.9x ) | `141480` <br>( 1.044 ) | `57376` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `17350044` <br>( 3.1x ) | `141484` <br>( 1.044 ) | `57376` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `12566545` <br>( 4.3x ) | `141486` <br>( 1.044 ) | `57376` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `10234681` <br>( 5.3x ) | `141484` <br>( 1.044 ) | `57376` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8243496` <br>( 6.6x ) | `141482` <br>( 1.044 ) | `57376` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `7703918` <br>( 7.1x ) | `141492` <br>( 1.044 ) | `57376` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `71875081` <br>( 0.8x ) | `134710` <br>( 0.994 ) | `57376` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `71875084` <br>( 0.8x ) | `134714` <br>( 0.994 ) | `57376` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `71875083` <br>( 0.8x ) | `134712` <br>( 0.994 ) | `57376` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `71875081` <br>( 0.8x ) | `134710` <br>( 0.994 ) | `57376` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `71875085` <br>( 0.8x ) | `134716` <br>( 0.994 ) | `57376` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `71875083` <br>( 0.8x ) | `134714` <br>( 0.994 ) | `57376` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1906120` <br>( 0.9x ) | `581808` <br>( 1.879 ) | `7408` <br>( 1.121 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `1906120` <br>( 0.9x ) | `581808` <br>( 1.879 ) | `7408` <br>( 1.121 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1906336` <br>( 0.9x ) | `581846` <br>( 1.88 ) | `7408` <br>( 1.121 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1676982` <br>( **Base** ) | `309566` <br>( **Base** ) | `6608` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `1676982` <br>( 1.0x ) | `309566` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `1675869` <br>( 1.0x ) | `309664` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1675869` <br>( 1.0x ) | `309662` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1675869` <br>( 1.0x ) | `309664` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1675869` <br>( 1.0x ) | `309662` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1675869` <br>( 1.0x ) | `309662` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1675869` <br>( 1.0x ) | `309668` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `972646` <br>( 1.7x ) | `311694` <br>( 1.007 ) | `6608` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `701078` <br>( 2.4x ) | `311694` <br>( 1.007 ) | `6608` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `565294` <br>( 3.0x ) | `311694` <br>( 1.007 ) | `6608` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `499819` <br>( 3.4x ) | `311694` <br>( 1.007 ) | `6608` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `491381` <br>( 3.4x ) | `311694` <br>( 1.007 ) | `6608` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `488958` <br>( 3.4x ) | `311694` <br>( 1.007 ) | `6608` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1675869` <br>( 1.0x ) | `309662` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1675869` <br>( 1.0x ) | `309662` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1675869` <br>( 1.0x ) | `309662` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1675869` <br>( 1.0x ) | `309666` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1675869` <br>( 1.0x ) | `309662` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1675869` <br>( 1.0x ) | `309666` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `49811861` <br>( 0.9x ) | `590114` <br>( 1.815 ) | `182832` <br>( 2.089 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `59842412` <br>( 0.8x ) | `521630` <br>( 1.604 ) | `182832` <br>( 2.089 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `49721351` <br>( 0.9x ) | `579290` <br>( 1.782 ) | `182832` <br>( 2.089 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `49721351` <br>( 0.9x ) | `579290` <br>( 1.782 ) | `182832` <br>( 2.089 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `49721351` <br>( 0.9x ) | `579290` <br>( 1.782 ) | `182832` <br>( 2.089 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `49721351` <br>( 0.9x ) | `579290` <br>( 1.782 ) | `182832` <br>( 2.089 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `49721351` <br>( 0.9x ) | `579290` <br>( 1.782 ) | `182832` <br>( 2.089 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `49721351` <br>( 0.9x ) | `579290` <br>( 1.782 ) | `182832` <br>( 2.089 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `59205294` <br>( 0.8x ) | `526602` <br>( 1.62 ) | `182832` <br>( 2.089 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `59205294` <br>( 0.8x ) | `526602` <br>( 1.62 ) | `182832` <br>( 2.089 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `59205294` <br>( 0.8x ) | `526602` <br>( 1.62 ) | `182832` <br>( 2.089 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `59205294` <br>( 0.8x ) | `526602` <br>( 1.62 ) | `182832` <br>( 2.089 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `59205294` <br>( 0.8x ) | `526602` <br>( 1.62 ) | `182832` <br>( 2.089 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `59205294` <br>( 0.8x ) | `526602` <br>( 1.62 ) | `182832` <br>( 2.089 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `46954115` <br>( **Base** ) | `325140` <br>( **Base** ) | `87512` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `46789833` <br>( 1.0x ) | `321668` <br>( 0.989 ) | `87512` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `46954107` <br>( 1.0x ) | `325058` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `46954107` <br>( 1.0x ) | `325062` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `46954108` <br>( 1.0x ) | `325072` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `46954107` <br>( 1.0x ) | `325074` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `46954104` <br>( 1.0x ) | `325064` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `46954110` <br>( 1.0x ) | `325076` <br>( 1.0 ) | `87512` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `22973702` <br>( 2.0x ) | `326742` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `16895139` <br>( 2.8x ) | `326742` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `14583636` <br>( 3.2x ) | `326726` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `13550515` <br>( 3.5x ) | `326760` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `13464704` <br>( 3.5x ) | `326736` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `13466570` <br>( 3.5x ) | `326734` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `46789820` <br>( 1.0x ) | `321586` <br>( 0.989 ) | `87512` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `46789821` <br>( 1.0x ) | `321584` <br>( 0.989 ) | `87512` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `46789824` <br>( 1.0x ) | `321600` <br>( 0.989 ) | `87512` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `46789824` <br>( 1.0x ) | `321614` <br>( 0.989 ) | `87512` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `46789824` <br>( 1.0x ) | `321604` <br>( 0.989 ) | `87512` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `46789820` <br>( 1.0x ) | `321582` <br>( 0.989 ) | `87512` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-GCC-O3-spike_rv64.csv) to download the raw files for this benchmark.