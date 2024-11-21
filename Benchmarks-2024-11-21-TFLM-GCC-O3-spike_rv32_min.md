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






## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -O3, Target: spike_rv32_min )



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `53179108` <br>( 0.3x ) | `200684` <br>( 0.814 ) | `36200` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `53184241` <br>( 0.3x ) | `200752` <br>( 0.815 ) | `36200` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `53184241` <br>( 0.3x ) | `200752` <br>( 0.815 ) | `36200` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `53184241` <br>( 0.3x ) | `200752` <br>( 0.815 ) | `36200` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `53184241` <br>( 0.3x ) | `200752` <br>( 0.815 ) | `36200` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `53184241` <br>( 0.3x ) | `200752` <br>( 0.815 ) | `36200` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `53184241` <br>( 0.3x ) | `200752` <br>( 0.815 ) | `36200` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15413284` <br>( **Base** ) | `246396` <br>( **Base** ) | `36216` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `15231597` <br>( 1.0x ) | `242140` <br>( 0.983 ) | `36216` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `15413288` <br>( 1.0x ) | `246436` <br>( 1.0 ) | `36216` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15413288` <br>( 1.0x ) | `246436` <br>( 1.0 ) | `36216` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15413288` <br>( 1.0x ) | `246436` <br>( 1.0 ) | `36216` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15413288` <br>( 1.0x ) | `246436` <br>( 1.0 ) | `36216` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15413288` <br>( 1.0x ) | `246436` <br>( 1.0 ) | `36216` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15413288` <br>( 1.0x ) | `246436` <br>( 1.0 ) | `36216` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `7302947` <br>( 2.1x ) | `248196` <br>( 1.007 ) | `36216` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5191489` <br>( 3.0x ) | `248196` <br>( 1.007 ) | `36216` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3756987` <br>( 4.1x ) | `248196` <br>( 1.007 ) | `36216` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3719395` <br>( 4.1x ) | `248196` <br>( 1.007 ) | `36216` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3722784` <br>( 4.1x ) | `248196` <br>( 1.007 ) | `36216` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3726173` <br>( 4.1x ) | `248196` <br>( 1.007 ) | `36216` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `15231601` <br>( 1.0x ) | `242180` <br>( 0.983 ) | `36216` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15231601` <br>( 1.0x ) | `242180` <br>( 0.983 ) | `36216` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15231601` <br>( 1.0x ) | `242180` <br>( 0.983 ) | `36216` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15231601` <br>( 1.0x ) | `242180` <br>( 0.983 ) | `36216` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15231601` <br>( 1.0x ) | `242180` <br>( 0.983 ) | `36216` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15231601` <br>( 1.0x ) | `242180` <br>( 0.983 ) | `36216` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `169739643` <br>( 0.3x ) | `251568` <br>( 0.896 ) | `68972` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `169739643` <br>( 0.3x ) | `251528` <br>( 0.896 ) | `68972` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `169739643` <br>( 0.3x ) | `251528` <br>( 0.896 ) | `68972` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `169739643` <br>( 0.3x ) | `251528` <br>( 0.896 ) | `68972` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `169739643` <br>( 0.3x ) | `251528` <br>( 0.896 ) | `68972` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `169739643` <br>( 0.3x ) | `251528` <br>( 0.896 ) | `68972` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `169739643` <br>( 0.3x ) | `251528` <br>( 0.896 ) | `68972` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54527190` <br>( **Base** ) | `280652` <br>( **Base** ) | `68972` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72570894` <br>( 0.8x ) | `279704` <br>( 0.997 ) | `68972` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `54649796` <br>( 1.0x ) | `280608` <br>( 1.0 ) | `68972` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54649796` <br>( 1.0x ) | `280608` <br>( 1.0 ) | `68972` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54649796` <br>( 1.0x ) | `280608` <br>( 1.0 ) | `68972` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54649796` <br>( 1.0x ) | `280608` <br>( 1.0 ) | `68972` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54649796` <br>( 1.0x ) | `280608` <br>( 1.0 ) | `68972` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54649796` <br>( 1.0x ) | `280608` <br>( 1.0 ) | `68972` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `27854431` <br>( 2.0x ) | `289168` <br>( 1.03 ) | `68972` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `17587123` <br>( 3.1x ) | `289168` <br>( 1.03 ) | `68972` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `12971613` <br>( 4.2x ) | `289168` <br>( 1.03 ) | `68972` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `10719805` <br>( 5.1x ) | `289168` <br>( 1.03 ) | `68972` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8752490` <br>( 6.2x ) | `289168` <br>( 1.03 ) | `68972` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8218527` <br>( 6.6x ) | `289168` <br>( 1.03 ) | `68972` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `72693689` <br>( 0.8x ) | `279660` <br>( 0.996 ) | `68972` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `72693689` <br>( 0.8x ) | `279660` <br>( 0.996 ) | `68972` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `72693689` <br>( 0.8x ) | `279660` <br>( 0.996 ) | `68972` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `72693689` <br>( 0.8x ) | `279660` <br>( 0.996 ) | `68972` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `72693689` <br>( 0.8x ) | `279660` <br>( 0.996 ) | `68972` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `72693689` <br>( 0.8x ) | `279660` <br>( 0.996 ) | `68972` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2788715` <br>( 0.6x ) | `377836` <br>( 0.973 ) | `19416` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `2796033` <br>( 0.6x ) | `377900` <br>( 0.973 ) | `19416` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2796033` <br>( 0.6x ) | `377900` <br>( 0.973 ) | `19416` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2796033` <br>( 0.6x ) | `377900` <br>( 0.973 ) | `19416` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2796033` <br>( 0.6x ) | `377900` <br>( 0.973 ) | `19416` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2796033` <br>( 0.6x ) | `377900` <br>( 0.973 ) | `19416` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2796033` <br>( 0.6x ) | `377900` <br>( 0.973 ) | `19416` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1652471` <br>( **Base** ) | `388372` <br>( **Base** ) | `19416` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `2735891` <br>( 0.6x ) | `388376` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `1652471` <br>( 1.0x ) | `388436` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1652471` <br>( 1.0x ) | `388436` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1652471` <br>( 1.0x ) | `388436` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1652471` <br>( 1.0x ) | `388436` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1652471` <br>( 1.0x ) | `388436` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1652471` <br>( 1.0x ) | `388436` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1946801` <br>( 0.8x ) | `392968` <br>( 1.012 ) | `19416` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1719081` <br>( 1.0x ) | `392968` <br>( 1.012 ) | `19416` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1605221` <br>( 1.0x ) | `392968` <br>( 1.012 ) | `19416` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1548807` <br>( 1.1x ) | `392968` <br>( 1.012 ) | `19416` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1545117` <br>( 1.1x ) | `392968` <br>( 1.012 ) | `19416` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1544902` <br>( 1.1x ) | `392968` <br>( 1.012 ) | `19416` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2735891` <br>( 0.6x ) | `388440` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2735891` <br>( 0.6x ) | `388440` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2735891` <br>( 0.6x ) | `388440` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2735891` <br>( 0.6x ) | `388440` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2735891` <br>( 0.6x ) | `388440` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2735891` <br>( 0.6x ) | `388440` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `138781789` <br>( 0.3x ) | `474324` <br>( 0.912 ) | `134504` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `138781151` <br>( 0.3x ) | `474392` <br>( 0.912 ) | `134504` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `138781151` <br>( 0.3x ) | `474392` <br>( 0.912 ) | `134504` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `138781151` <br>( 0.3x ) | `474392` <br>( 0.912 ) | `134504` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `138781151` <br>( 0.3x ) | `474392` <br>( 0.912 ) | `134504` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `138781151` <br>( 0.3x ) | `474392` <br>( 0.912 ) | `134504` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `138781151` <br>( 0.3x ) | `474392` <br>( 0.912 ) | `134504` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46346274` <br>( **Base** ) | `520036` <br>( **Base** ) | `134520` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `45916524` <br>( 1.0x ) | `515780` <br>( 0.992 ) | `134520` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `46346343` <br>( 1.0x ) | `520076` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46346343` <br>( 1.0x ) | `520076` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46346343` <br>( 1.0x ) | `520076` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46346343` <br>( 1.0x ) | `520076` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46346343` <br>( 1.0x ) | `520076` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46346343` <br>( 1.0x ) | `520076` <br>( 1.0 ) | `134520` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `23269989` <br>( 2.0x ) | `521836` <br>( 1.003 ) | `134520` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `17353609` <br>( 2.7x ) | `521836` <br>( 1.003 ) | `134520` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `15109299` <br>( 3.1x ) | `521836` <br>( 1.003 ) | `134520` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `14081318` <br>( 3.3x ) | `521836` <br>( 1.003 ) | `134520` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `13998927` <br>( 3.3x ) | `521836` <br>( 1.003 ) | `134520` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `14002316` <br>( 3.3x ) | `521836` <br>( 1.003 ) | `134520` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `45916536` <br>( 1.0x ) | `515820` <br>( 0.992 ) | `134520` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45916536` <br>( 1.0x ) | `515820` <br>( 0.992 ) | `134520` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45916536` <br>( 1.0x ) | `515820` <br>( 0.992 ) | `134520` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45916536` <br>( 1.0x ) | `515820` <br>( 0.992 ) | `134520` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45916536` <br>( 1.0x ) | `515820` <br>( 0.992 ) | `134520` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45916536` <br>( 1.0x ) | `515820` <br>( 0.992 ) | `134520` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TFLM-GCC-O3-spike_rv32_min.csv) to download the raw files for this benchmark.