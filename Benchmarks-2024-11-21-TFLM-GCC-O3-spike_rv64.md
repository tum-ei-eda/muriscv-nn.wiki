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

- TFLM :  `8eb6b23de4470d6a8da3131650d6a67514dfa130`




### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -O3, Target: spike_rv64 )



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `60125667` <br>( 0.3x ) | `142754` <br>( 0.814 ) | `38384` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `60125665` <br>( 0.3x ) | `142756` <br>( 0.814 ) | `38384` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `60125665` <br>( 0.3x ) | `142756` <br>( 0.814 ) | `38384` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `60125665` <br>( 0.3x ) | `142756` <br>( 0.814 ) | `38384` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `60125665` <br>( 0.3x ) | `142756` <br>( 0.814 ) | `38384` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `60125665` <br>( 0.3x ) | `142756` <br>( 0.814 ) | `38384` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `60125665` <br>( 0.3x ) | `142756` <br>( 0.814 ) | `38384` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `15547874` <br>( **Base** ) | `175296` <br>( **Base** ) | `38392` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `15564730` <br>( 1.0x ) | `171678` <br>( 0.979 ) | `38392` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `15548076` <br>( 1.0x ) | `175944` <br>( 1.004 ) | `38392` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15548076` <br>( 1.0x ) | `175944` <br>( 1.004 ) | `38392` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15548076` <br>( 1.0x ) | `175944` <br>( 1.004 ) | `38392` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15548076` <br>( 1.0x ) | `175944` <br>( 1.004 ) | `38392` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15548076` <br>( 1.0x ) | `175944` <br>( 1.004 ) | `38392` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15548076` <br>( 1.0x ) | `175944` <br>( 1.004 ) | `38392` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `7130498` <br>( 2.2x ) | `176120` <br>( 1.005 ) | `38392` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4944334` <br>( 3.1x ) | `176120` <br>( 1.005 ) | `38392` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `3509602` <br>( 4.4x ) | `176120` <br>( 1.005 ) | `38392` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `3473787` <br>( 4.5x ) | `176120` <br>( 1.005 ) | `38392` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `3473787` <br>( 4.5x ) | `176120` <br>( 1.005 ) | `38392` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `3475652` <br>( 4.5x ) | `176120` <br>( 1.005 ) | `38392` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `15564932` <br>( 1.0x ) | `172326` <br>( 0.983 ) | `38392` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15564932` <br>( 1.0x ) | `172326` <br>( 0.983 ) | `38392` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15564932` <br>( 1.0x ) | `172326` <br>( 0.983 ) | `38392` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15564932` <br>( 1.0x ) | `172326` <br>( 0.983 ) | `38392` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15564932` <br>( 1.0x ) | `172326` <br>( 0.983 ) | `38392` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15564932` <br>( 1.0x ) | `172326` <br>( 0.983 ) | `38392` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `175254908` <br>( 0.3x ) | `189604` <br>( 0.906 ) | `71152` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `175252877` <br>( 0.3x ) | `189408` <br>( 0.905 ) | `71152` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `175252877` <br>( 0.3x ) | `189408` <br>( 0.905 ) | `71152` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `175252877` <br>( 0.3x ) | `189408` <br>( 0.905 ) | `71152` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `175252877` <br>( 0.3x ) | `189408` <br>( 0.905 ) | `71152` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `175252877` <br>( 0.3x ) | `189408` <br>( 0.905 ) | `71152` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `175252877` <br>( 0.3x ) | `189408` <br>( 0.905 ) | `71152` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `54373145` <br>( **Base** ) | `209342` <br>( **Base** ) | `71144` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `71909084` <br>( 0.8x ) | `208610` <br>( 0.997 ) | `71144` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `54363381` <br>( 1.0x ) | `209576` <br>( 1.001 ) | `71144` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `54363381` <br>( 1.0x ) | `209576` <br>( 1.001 ) | `71144` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `54363381` <br>( 1.0x ) | `209576` <br>( 1.001 ) | `71144` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `54363381` <br>( 1.0x ) | `209576` <br>( 1.001 ) | `71144` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `54363381` <br>( 1.0x ) | `209576` <br>( 1.001 ) | `71144` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `54363381` <br>( 1.0x ) | `209576` <br>( 1.001 ) | `71144` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `27949961` <br>( 1.9x ) | `215944` <br>( 1.032 ) | `71144` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `17334385` <br>( 3.1x ) | `215944` <br>( 1.032 ) | `71144` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `12550885` <br>( 4.3x ) | `215944` <br>( 1.032 ) | `71144` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `10219022` <br>( 5.3x ) | `215944` <br>( 1.032 ) | `71144` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8227838` <br>( 6.6x ) | `215944` <br>( 1.032 ) | `71144` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `7688255` <br>( 7.1x ) | `215944` <br>( 1.032 ) | `71144` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `71889822` <br>( 0.8x ) | `208844` <br>( 0.998 ) | `71144` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `71889822` <br>( 0.8x ) | `208844` <br>( 0.998 ) | `71144` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `71889822` <br>( 0.8x ) | `208844` <br>( 0.998 ) | `71144` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `71889822` <br>( 0.8x ) | `208844` <br>( 0.998 ) | `71144` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `71889822` <br>( 0.8x ) | `208844` <br>( 0.998 ) | `71144` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `71889822` <br>( 0.8x ) | `208844` <br>( 0.998 ) | `71144` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2776608` <br>( 0.6x ) | `334312` <br>( 0.977 ) | `21504` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `2776608` <br>( 0.6x ) | `334304` <br>( 0.977 ) | `21504` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `2776608` <br>( 0.6x ) | `334304` <br>( 0.977 ) | `21504` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `2776608` <br>( 0.6x ) | `334304` <br>( 0.977 ) | `21504` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `2776608` <br>( 0.6x ) | `334304` <br>( 0.977 ) | `21504` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `2776608` <br>( 0.6x ) | `334304` <br>( 0.977 ) | `21504` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `2776608` <br>( 0.6x ) | `334304` <br>( 0.977 ) | `21504` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `1638676` <br>( **Base** ) | `342084` <br>( **Base** ) | `21504` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `2721754` <br>( 0.6x ) | `342088` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `1638733` <br>( 1.0x ) | `342116` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1638733` <br>( 1.0x ) | `342116` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1638733` <br>( 1.0x ) | `342116` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1638733` <br>( 1.0x ) | `342116` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1638733` <br>( 1.0x ) | `342116` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1638733` <br>( 1.0x ) | `342116` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `2023559` <br>( 0.8x ) | `345396` <br>( 1.01 ) | `21504` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1751991` <br>( 0.9x ) | `345396` <br>( 1.01 ) | `21504` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1616207` <br>( 1.0x ) | `345396` <br>( 1.01 ) | `21504` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1550732` <br>( 1.1x ) | `345396` <br>( 1.01 ) | `21504` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1542294` <br>( 1.1x ) | `345396` <br>( 1.01 ) | `21504` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1539871` <br>( 1.1x ) | `345396` <br>( 1.01 ) | `21504` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2721873` <br>( 0.6x ) | `342120` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `2721873` <br>( 0.6x ) | `342120` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `2721873` <br>( 0.6x ) | `342120` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `2721873` <br>( 0.6x ) | `342120` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `2721873` <br>( 0.6x ) | `342120` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `2721873` <br>( 0.6x ) | `342120` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `153330307` <br>( 0.3x ) | `416396` <br>( 0.928 ) | `136688` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `153330343` <br>( 0.3x ) | `416398` <br>( 0.928 ) | `136688` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `153330343` <br>( 0.3x ) | `416398` <br>( 0.928 ) | `136688` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `153330343` <br>( 0.3x ) | `416398` <br>( 0.928 ) | `136688` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `153330343` <br>( 0.3x ) | `416398` <br>( 0.928 ) | `136688` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `153330343` <br>( 0.3x ) | `416398` <br>( 0.928 ) | `136688` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `153330343` <br>( 0.3x ) | `416398` <br>( 0.928 ) | `136688` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `46837647` <br>( **Base** ) | `448938` <br>( **Base** ) | `136696` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `46675429` <br>( 1.0x ) | `445320` <br>( 0.992 ) | `136696` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `46838364` <br>( 1.0x ) | `449586` <br>( 1.001 ) | `136696` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `46838364` <br>( 1.0x ) | `449586` <br>( 1.001 ) | `136696` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `46838364` <br>( 1.0x ) | `449586` <br>( 1.001 ) | `136696` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `46838364` <br>( 1.0x ) | `449586` <br>( 1.001 ) | `136696` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `46838364` <br>( 1.0x ) | `449586` <br>( 1.001 ) | `136696` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `46838364` <br>( 1.0x ) | `449586` <br>( 1.001 ) | `136696` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `22860551` <br>( 2.0x ) | `449762` <br>( 1.002 ) | `136696` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `16781991` <br>( 2.8x ) | `449762` <br>( 1.002 ) | `136696` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `14470487` <br>( 3.2x ) | `449762` <br>( 1.002 ) | `136696` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `13437360` <br>( 3.5x ) | `449762` <br>( 1.002 ) | `136696` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `13351556` <br>( 3.5x ) | `449762` <br>( 1.002 ) | `136696` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `13353421` <br>( 3.5x ) | `449762` <br>( 1.002 ) | `136696` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `46681110` <br>( 1.0x ) | `445968` <br>( 0.993 ) | `136696` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `46681110` <br>( 1.0x ) | `445968` <br>( 0.993 ) | `136696` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `46681110` <br>( 1.0x ) | `445968` <br>( 0.993 ) | `136696` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `46681110` <br>( 1.0x ) | `445968` <br>( 0.993 ) | `136696` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `46681110` <br>( 1.0x ) | `445968` <br>( 0.993 ) | `136696` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `46681110` <br>( 1.0x ) | `445968` <br>( 0.993 ) | `136696` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TFLM-GCC-O3-spike_rv64.csv) to download the raw files for this benchmark.