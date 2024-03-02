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
| `43866579` <br>( 0.4x ) | `146818` <br>( 0.865 ) | `36124` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `34218522` <br>( 0.5x ) | `152592` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `32425850` <br>( 0.5x ) | `152592` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31529514` <br>( 0.5x ) | `152592` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31081346` <br>( 0.5x ) | `152592` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31084735` <br>( 0.5x ) | `152592` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31088124` <br>( 0.5x ) | `152592` <br>( 0.899 ) | `36132` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15578007` <br>( **Base** ) | `169664` <br>( **Base** ) | `36124` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `6156569` <br>( 2.5x ) | `180672` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5137981` <br>( 3.0x ) | `180672` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4628797` <br>( 3.4x ) | `180672` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4333530` <br>( 3.6x ) | `180672` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4336919` <br>( 3.6x ) | `180672` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4340308` <br>( 3.6x ) | `180672` <br>( 1.065 ) | `36132` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4148823` <br>( 3.8x ) | `169846` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2888101` <br>( 5.4x ) | `169846` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2207783` <br>( 7.1x ) | `169846` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2165295` <br>( 7.2x ) | `169846` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2168684` <br>( 7.2x ) | `169846` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2172073` <br>( 7.2x ) | `169846` <br>( 1.001 ) | `36124` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `134767818` <br>( 0.4x ) | `188450` <br>( 0.926 ) | `68892` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `58923571` <br>( 1.0x ) | `194366` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `49166915` <br>( 1.2x ) | `194366` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `46820011` <br>( 1.2x ) | `194366` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `46386207` <br>( 1.3x ) | `194366` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `46389596` <br>( 1.3x ) | `194366` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `46392985` <br>( 1.3x ) | `194366` <br>( 0.955 ) | `68900` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `58410132` <br>( **Base** ) | `203488` <br>( **Base** ) | `68888` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `28265873` <br>( 2.1x ) | `214948` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `19614629` <br>( 3.0x ) | `214948` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15559453` <br>( 3.8x ) | `214948` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13715478` <br>( 4.3x ) | `214948` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12817747` <br>( 4.6x ) | `214948` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12145296` <br>( 4.8x ) | `214948` <br>( 1.056 ) | `68896` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15338238` <br>( 3.8x ) | `204360` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9753250` <br>( 6.0x ) | `204360` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7206516` <br>( 8.1x ) | `204360` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5963940` <br>( 9.8x ) | `204360` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5038841` <br>( 11.6x ) | `204360` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4793026` <br>( 12.2x ) | `204360` <br>( 1.004 ) | `68888` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3076916` <br>( 0.6x ) | `342268` <br>( 0.988 ) | `19376` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `906851` <br>( 1.9x ) | `344048` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `676579` <br>( 2.5x ) | `344048` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `561443` <br>( 3.0x ) | `344048` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `503875` <br>( 3.4x ) | `344048` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `475091` <br>( 3.6x ) | `344048` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `471507` <br>( 3.6x ) | `344048` <br>( 0.993 ) | `19376` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1693264` <br>( **Base** ) | `346482` <br>( **Base** ) | `19376` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `594682` <br>( 2.8x ) | `349764` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `480762` <br>( 3.5x ) | `349764` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `423802` <br>( 4.0x ) | `349764` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `395322` <br>( 4.3x ) | `349764` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `381082` <br>( 4.4x ) | `349764` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `379298` <br>( 4.5x ) | `349764` <br>( 1.009 ) | `19376` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `594835` <br>( 2.8x ) | `347090` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `478155` <br>( 3.5x ) | `347090` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `419815` <br>( 4.0x ) | `347090` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `390969` <br>( 4.3x ) | `347090` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `387338` <br>( 4.4x ) | `347090` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `385482` <br>( 4.4x ) | `347090` <br>( 1.002 ) | `19376` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `114181496` <br>( 0.4x ) | `420578` <br>( 0.948 ) | `134452` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `72046415` <br>( 0.6x ) | `426304` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `66885007` <br>( 0.7x ) | `426304` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `64433327` <br>( 0.7x ) | `426304` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63401023` <br>( 0.7x ) | `426304` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `62985028` <br>( 0.7x ) | `426304` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `62956133` <br>( 0.7x ) | `426304` <br>( 0.961 ) | `134460` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `46664886` <br>( **Base** ) | `443424` <br>( **Base** ) | `134452` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `19578144` <br>( 2.4x ) | `454368` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16674880` <br>( 2.8x ) | `454368` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15283264` <br>( 3.1x ) | `454368` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14782413` <br>( 3.2x ) | `454368` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14579282` <br>( 3.2x ) | `454368` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14565235` <br>( 3.2x ) | `454368` <br>( 1.025 ) | `134460` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13654131` <br>( 3.4x ) | `443598` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10321491` <br>( 4.5x ) | `443598` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9025107` <br>( 5.2x ) | `443598` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8519591` <br>( 5.5x ) | `443598` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8474590` <br>( 5.5x ) | `443598` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8477979` <br>( 5.5x ) | `443598` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |







## Original data

Click [here](Benchmarks-2024-03-02-TFLM-LLVM-Os.csv) to download the raw files for this benchmark.