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

- TFLM :  main



- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes





## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -Os)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `39299342` <br>( 0.4x ) | `147084` <br>( 0.869 ) | `36124` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `33496385` <br>( 0.5x ) | `153006` <br>( 0.904 ) | `36132` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31703713` <br>( 0.5x ) | `153006` <br>( 0.904 ) | `36132` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30807377` <br>( 0.5x ) | `153006` <br>( 0.904 ) | `36132` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30359209` <br>( 0.5x ) | `153006` <br>( 0.904 ) | `36132` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30362598` <br>( 0.5x ) | `153006` <br>( 0.904 ) | `36132` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30362598` <br>( 0.5x ) | `153006` <br>( 0.904 ) | `36132` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15090016` <br>( **Base** ) | `169224` <br>( **Base** ) | `36124` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `6137776` <br>( 2.5x ) | `179646` <br>( 1.062 ) | `36132` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5135085` <br>( 2.9x ) | `179646` <br>( 1.062 ) | `36132` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4633837` <br>( 3.3x ) | `179646` <br>( 1.062 ) | `36132` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4346506` <br>( 3.5x ) | `179646` <br>( 1.062 ) | `36132` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4346506` <br>( 3.5x ) | `179646` <br>( 1.062 ) | `36132` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4349895` <br>( 3.5x ) | `179646` <br>( 1.062 ) | `36132` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4078875` <br>( 3.7x ) | `169580` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2823897` <br>( 5.3x ) | `169580` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2146579` <br>( 7.0x ) | `169580` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2105591` <br>( 7.2x ) | `169580` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2108980` <br>( 7.2x ) | `169580` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2112369` <br>( 7.1x ) | `169580` <br>( 1.002 ) | `36124` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `121052920` <br>( 0.5x ) | `188882` <br>( 0.929 ) | `68892` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `56888712` <br>( 1.0x ) | `194748` <br>( 0.958 ) | `68900` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `47132056` <br>( 1.2x ) | `194748` <br>( 0.958 ) | `68900` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44785152` <br>( 1.3x ) | `194748` <br>( 0.958 ) | `68900` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44351348` <br>( 1.3x ) | `194748` <br>( 0.958 ) | `68900` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44354737` <br>( 1.3x ) | `194748` <br>( 0.958 ) | `68900` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44354737` <br>( 1.3x ) | `194748` <br>( 0.958 ) | `68900` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `56368604` <br>( **Base** ) | `203240` <br>( **Base** ) | `68888` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `26152066` <br>( 2.2x ) | `213890` <br>( 1.052 ) | `68896` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18287279` <br>( 3.1x ) | `213890` <br>( 1.052 ) | `68896` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14600743` <br>( 3.9x ) | `213890` <br>( 1.052 ) | `68896` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12924704` <br>( 4.4x ) | `213890` <br>( 1.052 ) | `68896` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12105504` <br>( 4.7x ) | `213890` <br>( 1.052 ) | `68896` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11494493` <br>( 4.9x ) | `213890` <br>( 1.052 ) | `68896` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15254317` <br>( 3.7x ) | `204312` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9671121` <br>( 5.8x ) | `204312` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7125283` <br>( 7.9x ) | `204312` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5883155` <br>( 9.6x ) | `204312` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4958280` <br>( 11.4x ) | `204312` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4712577` <br>( 12.0x ) | `204312` <br>( 1.005 ) | `68888` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2804252` <br>( 0.6x ) | `342440` <br>( 0.988 ) | `19392` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `898457` <br>( 1.9x ) | `344372` <br>( 0.993 ) | `19392` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `668185` <br>( 2.5x ) | `344372` <br>( 0.993 ) | `19392` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `553049` <br>( 3.1x ) | `344372` <br>( 0.993 ) | `19392` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `495481` <br>( 3.4x ) | `344372` <br>( 0.993 ) | `19392` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `466697` <br>( 3.6x ) | `344372` <br>( 0.993 ) | `19392` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `466502` <br>( 3.6x ) | `344372` <br>( 0.993 ) | `19392` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1688600` <br>( **Base** ) | `346650` <br>( **Base** ) | `19392` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `598054` <br>( 2.8x ) | `350118` <br>( 1.01 ) | `19392` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `484134` <br>( 3.5x ) | `350118` <br>( 1.01 ) | `19392` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `427174` <br>( 4.0x ) | `350118` <br>( 1.01 ) | `19392` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `398694` <br>( 4.2x ) | `350118` <br>( 1.01 ) | `19392` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `384454` <br>( 4.4x ) | `350118` <br>( 1.01 ) | `19392` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `382670` <br>( 4.4x ) | `350118` <br>( 1.01 ) | `19392` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `595014` <br>( 2.8x ) | `347312` <br>( 1.002 ) | `19392` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `478334` <br>( 3.5x ) | `347312` <br>( 1.002 ) | `19392` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `419994` <br>( 4.0x ) | `347312` <br>( 1.002 ) | `19392` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `391148` <br>( 4.3x ) | `347312` <br>( 1.002 ) | `19392` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `387517` <br>( 4.4x ) | `347312` <br>( 1.002 ) | `19392` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `385661` <br>( 4.4x ) | `347312` <br>( 1.002 ) | `19392` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `103598379` <br>( 0.4x ) | `420846` <br>( 0.95 ) | `134452` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | 0 | - |
| `72380788` <br>( 0.6x ) | `426716` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `67219380` <br>( 0.7x ) | `426716` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `64767700` <br>( 0.7x ) | `426716` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63735396` <br>( 0.7x ) | `426716` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63319401` <br>( 0.7x ) | `426716` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63287117` <br>( 0.7x ) | `426716` <br>( 0.963 ) | `134460` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45201566` <br>( **Base** ) | `442988` <br>( **Base** ) | `134452` <br>( **Base** ) | 128 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `19574269` <br>( 2.3x ) | `453356` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16707869` <br>( 2.7x ) | `453356` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15334685` <br>( 2.9x ) | `453356` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14833834` <br>( 3.0x ) | `453356` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14627314` <br>( 3.1x ) | `453356` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14613267` <br>( 3.1x ) | `453356` <br>( 1.023 ) | `134460` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13374516` <br>( 3.4x ) | `443346` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10053516` <br>( 4.5x ) | `443346` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8762088` <br>( 5.2x ) | `443346` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8258098` <br>( 5.5x ) | `443346` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8213718` <br>( 5.5x ) | `443346` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8217107` <br>( 5.5x ) | `443346` <br>( 1.001 ) | `134452` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |







## Original data

Click [here](Benchmarks-2024-06-29-TFLM-LLVM-Os.csv) to download the raw files for this benchmark.