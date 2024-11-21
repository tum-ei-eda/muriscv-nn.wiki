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


- LLVM/Clang:
  - `clang version 18.1.8 (https://github.com/llvm/llvm-project.git 3b5b5c1ec4a3095ab096dd780e84d7ab81f3d7ff)`
  - Linker: lld (TODO)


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






## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -O3, Target: spike_rv32_min )



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `38345597` <br>( 0.4x ) | `212548` <br>( 0.886 ) | `35992` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `28095021` <br>( 0.5x ) | `227256` <br>( 0.947 ) | `35992` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `26689749` <br>( 0.6x ) | `227256` <br>( 0.947 ) | `35992` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25985485` <br>( 0.6x ) | `227256` <br>( 0.947 ) | `35992` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25636742` <br>( 0.6x ) | `227256` <br>( 0.947 ) | `35992` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `41483486` <br>( 0.4x ) | `227256` <br>( 0.947 ) | `35992` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `41490264` <br>( 0.4x ) | `227256` <br>( 0.947 ) | `35992` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15093301` <br>( **Base** ) | `239860` <br>( **Base** ) | `35992` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `14894000` <br>( 1.0x ) | `239548` <br>( 0.999 ) | `35992` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `5356284` <br>( 2.8x ) | `257488` <br>( 1.073 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4930543` <br>( 3.1x ) | `257488` <br>( 1.073 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4612532` <br>( 3.3x ) | `257488` <br>( 1.073 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5364165` <br>( 2.8x ) | `257488` <br>( 1.073 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13833479` <br>( 1.1x ) | `257488` <br>( 1.073 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13836868` <br>( 1.1x ) | `257488` <br>( 1.073 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4072290` <br>( 3.7x ) | `242028` <br>( 1.009 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2817328` <br>( 5.4x ) | `242028` <br>( 1.009 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2140018` <br>( 7.1x ) | `242028` <br>( 1.009 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2099034` <br>( 7.2x ) | `242028` <br>( 1.009 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2102423` <br>( 7.2x ) | `242028` <br>( 1.009 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2105812` <br>( 7.2x ) | `242028` <br>( 1.009 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `6409949` <br>( 2.4x ) | `258360` <br>( 1.077 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5740150` <br>( 2.6x ) | `258360` <br>( 1.077 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5405131` <br>( 2.8x ) | `258360` <br>( 1.077 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6489780` <br>( 2.3x ) | `258360` <br>( 1.077 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14962838` <br>( 1.0x ) | `258360` <br>( 1.077 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14969616` <br>( 1.0x ) | `258360` <br>( 1.077 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `119733582` <br>( 0.5x ) | `252872` <br>( 0.935 ) | `68760` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `52090761` <br>( 1.1x ) | `269292` <br>( 0.995 ) | `68760` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `44429316` <br>( 1.3x ) | `269292` <br>( 0.995 ) | `68760` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `82726472` <br>( 0.7x ) | `269292` <br>( 0.995 ) | `68760` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `107642711` <br>( 0.5x ) | `269292` <br>( 0.995 ) | `68760` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `122981451` <br>( 0.5x ) | `269292` <br>( 0.995 ) | `68760` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `122988229` <br>( 0.5x ) | `269292` <br>( 0.995 ) | `68760` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `56124814` <br>( **Base** ) | `270580` <br>( **Base** ) | `68760` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72286157` <br>( 0.8x ) | `270068` <br>( 0.998 ) | `68760` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `11827718` <br>( 4.7x ) | `292172` <br>( 1.08 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `11328993` <br>( 5.0x ) | `292172` <br>( 1.08 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14188577` <br>( 4.0x ) | `292172` <br>( 1.08 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15675764` <br>( 3.6x ) | `292172` <br>( 1.08 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16353108` <br>( 3.4x ) | `292172` <br>( 1.08 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `35569606` <br>( 1.6x ) | `292172` <br>( 1.08 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15161479` <br>( 3.7x ) | `273312` <br>( 1.01 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9578731` <br>( 5.9x ) | `273312` <br>( 1.01 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `7033117` <br>( 8.0x ) | `273312` <br>( 1.01 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5791101` <br>( 9.7x ) | `273312` <br>( 1.01 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4866282` <br>( 11.5x ) | `273312` <br>( 1.01 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4620607` <br>( 12.1x ) | `273312` <br>( 1.01 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `17488850` <br>( 3.2x ) | `291356` <br>( 1.077 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16456569` <br>( 3.4x ) | `291356` <br>( 1.077 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17217426` <br>( 3.3x ) | `291356` <br>( 1.077 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16930877` <br>( 3.3x ) | `291356` <br>( 1.077 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16466509` <br>( 3.4x ) | `291356` <br>( 1.077 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `43252927` <br>( 1.3x ) | `291356` <br>( 1.077 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2808877` <br>( 0.6x ) | `382532` <br>( 0.979 ) | `19336` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `804495` <br>( 2.1x ) | `385964` <br>( 0.988 ) | `19336` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `630991` <br>( 2.7x ) | `385964` <br>( 0.988 ) | `19336` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `540527` <br>( 3.1x ) | `385964` <br>( 0.988 ) | `19336` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `495295` <br>( 3.4x ) | `385964` <br>( 0.988 ) | `19336` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `472679` <br>( 3.6x ) | `385964` <br>( 0.988 ) | `19336` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2228087` <br>( 0.8x ) | `385964` <br>( 0.988 ) | `19336` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1693924` <br>( **Base** ) | `390612` <br>( **Base** ) | `19336` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `3043273` <br>( 0.6x ) | `390616` <br>( 1.0 ) | `19336` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `557426` <br>( 3.0x ) | `395828` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `470192` <br>( 3.6x ) | `395828` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `424976` <br>( 4.0x ) | `395828` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `402368` <br>( 4.2x ) | `395828` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `391064` <br>( 4.3x ) | `395828` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1327726` <br>( 1.3x ) | `395828` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1941391` <br>( 0.9x ) | `391768` <br>( 1.003 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1824711` <br>( 0.9x ) | `391768` <br>( 1.003 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1766371` <br>( 1.0x ) | `391768` <br>( 1.003 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1737525` <br>( 1.0x ) | `391768` <br>( 1.003 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1733894` <br>( 1.0x ) | `391768` <br>( 1.003 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1732038` <br>( 1.0x ) | `391768` <br>( 1.003 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `792381` <br>( 2.1x ) | `395832` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `610555` <br>( 2.8x ) | `395832` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `515995` <br>( 3.3x ) | `395832` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `468715` <br>( 3.6x ) | `395832` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `445075` <br>( 3.8x ) | `395832` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `2356649` <br>( 0.7x ) | `395832` <br>( 1.013 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `101114236` <br>( 0.4x ) | `486188` <br>( 0.947 ) | `134296` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `67886948` <br>( 0.7x ) | `500896` <br>( 0.975 ) | `134296` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `65567553` <br>( 0.7x ) | `500896` <br>( 0.975 ) | `134296` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `65687185` <br>( 0.7x ) | `500896` <br>( 0.975 ) | `134296` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `71487350` <br>( 0.6x ) | `500896` <br>( 0.975 ) | `134296` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78000714` <br>( 0.6x ) | `500896` <br>( 0.975 ) | `134296` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `103503534` <br>( 0.4x ) | `500896` <br>( 0.975 ) | `134296` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45135510` <br>( **Base** ) | `513500` <br>( **Base** ) | `134296` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `44649265` <br>( 1.0x ) | `513188` <br>( 0.999 ) | `134296` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `17467082` <br>( 2.6x ) | `531128` <br>( 1.034 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17018542` <br>( 2.7x ) | `531128` <br>( 1.034 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18203883` <br>( 2.5x ) | `531128` <br>( 1.034 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21350208` <br>( 2.1x ) | `531128` <br>( 1.034 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `24876654` <br>( 1.8x ) | `531128` <br>( 1.034 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `38835797` <br>( 1.2x ) | `531128` <br>( 1.034 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13244004` <br>( 3.4x ) | `515668` <br>( 1.004 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9923028` <br>( 4.5x ) | `515668` <br>( 1.004 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8631612` <br>( 5.2x ) | `515668` <br>( 1.004 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8127628` <br>( 5.6x ) | `515668` <br>( 1.004 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8083251` <br>( 5.6x ) | `515668` <br>( 1.004 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8086640` <br>( 5.6x ) | `515668` <br>( 1.004 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `20235231` <br>( 2.2x ) | `532000` <br>( 1.036 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `19949796` <br>( 2.3x ) | `532000` <br>( 1.036 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `21464513` <br>( 2.1x ) | `532000` <br>( 1.036 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `24610790` <br>( 1.8x ) | `532000` <br>( 1.036 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `28137212` <br>( 1.6x ) | `532000` <br>( 1.036 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `42099732` <br>( 1.1x ) | `532000` <br>( 1.036 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TFLM-LLVM-O3-spike_rv32_min.csv) to download the raw files for this benchmark.