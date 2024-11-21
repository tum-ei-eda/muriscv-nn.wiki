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






## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -Os, Target: spike_rv32_min )



<a name="20241121-tflm-tflmi-llvm-os-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `39232458` <br>( 0.4x ) | `198384` <br>( 0.854 ) | `35992` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `33270646` <br>( 0.5x ) | `203752` <br>( 0.877 ) | `35992` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `31477974` <br>( 0.5x ) | `203752` <br>( 0.877 ) | `35992` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `30581638` <br>( 0.5x ) | `203752` <br>( 0.877 ) | `35992` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `30133470` <br>( 0.5x ) | `203752` <br>( 0.877 ) | `35992` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `30136859` <br>( 0.5x ) | `203752` <br>( 0.877 ) | `35992` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `30136859` <br>( 0.5x ) | `203752` <br>( 0.877 ) | `35992` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15024007` <br>( **Base** ) | `232312` <br>( **Base** ) | `35992` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `14912371` <br>( 1.0x ) | `231124` <br>( 0.995 ) | `35992` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `6082522` <br>( 2.5x ) | `242064` <br>( 1.042 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5075860` <br>( 3.0x ) | `242064` <br>( 1.042 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4572628` <br>( 3.3x ) | `242064` <br>( 1.042 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4283313` <br>( 3.5x ) | `242064` <br>( 1.042 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4283313` <br>( 3.5x ) | `242064` <br>( 1.042 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4290091` <br>( 3.5x ) | `242064` <br>( 1.042 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4098330` <br>( 3.7x ) | `233004` <br>( 1.003 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2843352` <br>( 5.3x ) | `233004` <br>( 1.003 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2166034` <br>( 6.9x ) | `233004` <br>( 1.003 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2125046` <br>( 7.1x ) | `233004` <br>( 1.003 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2128435` <br>( 7.1x ) | `233004` <br>( 1.003 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2131824` <br>( 7.0x ) | `233004` <br>( 1.003 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `6839842` <br>( 2.2x ) | `240704` <br>( 1.036 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5872428` <br>( 2.6x ) | `240704` <br>( 1.036 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5388820` <br>( 2.8x ) | `240704` <br>( 1.036 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5119237` <br>( 2.9x ) | `240704` <br>( 1.036 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5119237` <br>( 2.9x ) | `240704` <br>( 1.036 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5126015` <br>( 2.9x ) | `240704` <br>( 1.036 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-os-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `120983358` <br>( 0.5x ) | `241288` <br>( 0.914 ) | `68760` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `56488584` <br>( 1.0x ) | `246380` <br>( 0.934 ) | `68760` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `46731928` <br>( 1.2x ) | `246380` <br>( 0.934 ) | `68760` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `44385024` <br>( 1.3x ) | `246380` <br>( 0.934 ) | `68760` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `43951220` <br>( 1.3x ) | `246380` <br>( 0.934 ) | `68760` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `43954609` <br>( 1.3x ) | `246380` <br>( 0.934 ) | `68760` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `43954609` <br>( 1.3x ) | `246380` <br>( 0.934 ) | `68760` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `56260946` <br>( **Base** ) | `263904` <br>( **Base** ) | `68760` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72452688` <br>( 0.8x ) | `263040` <br>( 0.997 ) | `68760` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `26482258` <br>( 2.1x ) | `273964` <br>( 1.038 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18420860` <br>( 3.1x ) | `273964` <br>( 1.038 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14642164` <br>( 3.8x ) | `273964` <br>( 1.038 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `12924141` <br>( 4.4x ) | `273964` <br>( 1.038 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `12084461` <br>( 4.7x ) | `273964` <br>( 1.038 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `11461479` <br>( 4.9x ) | `273964` <br>( 1.038 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15265177` <br>( 3.7x ) | `265700` <br>( 1.007 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9682429` <br>( 5.8x ) | `265700` <br>( 1.007 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `7136815` <br>( 7.9x ) | `265700` <br>( 1.007 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5894799` <br>( 9.5x ) | `265700` <br>( 1.007 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4969980` <br>( 11.3x ) | `265700` <br>( 1.007 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4724305` <br>( 11.9x ) | `265700` <br>( 1.007 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `20234944` <br>( 2.8x ) | `272360` <br>( 1.032 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14139266` <br>( 4.0x ) | `272360` <br>( 1.032 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `11281990` <br>( 5.0x ) | `272360` <br>( 1.032 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `9983717` <br>( 5.6x ) | `272360` <br>( 1.032 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `9348837` <br>( 6.0x ) | `272360` <br>( 1.032 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `8879455` <br>( 6.3x ) | `272360` <br>( 1.032 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-os-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2791918` <br>( 0.6x ) | `380888` <br>( 0.979 ) | `19336` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `903686` <br>( 1.9x ) | `382836` <br>( 0.984 ) | `19336` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `673414` <br>( 2.5x ) | `382836` <br>( 0.984 ) | `19336` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `558278` <br>( 3.0x ) | `382836` <br>( 0.984 ) | `19336` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `500710` <br>( 3.4x ) | `382836` <br>( 0.984 ) | `19336` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `471926` <br>( 3.6x ) | `382836` <br>( 0.984 ) | `19336` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `471731` <br>( 3.6x ) | `382836` <br>( 0.984 ) | `19336` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1689241` <br>( **Base** ) | `389104` <br>( **Base** ) | `19336` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `3041919` <br>( 0.6x ) | `389108` <br>( 1.0 ) | `19336` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `597099` <br>( 2.8x ) | `392988` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `483179` <br>( 3.5x ) | `392988` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `426219` <br>( 4.0x ) | `392988` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `397739` <br>( 4.2x ) | `392988` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `383499` <br>( 4.4x ) | `392988` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `381715` <br>( 4.4x ) | `392988` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1944832` <br>( 0.9x ) | `390844` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1828152` <br>( 0.9x ) | `390844` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1769812` <br>( 1.0x ) | `390844` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1740966` <br>( 1.0x ) | `390844` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1737335` <br>( 1.0x ) | `390844` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1735479` <br>( 1.0x ) | `390844` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `929404` <br>( 1.8x ) | `392992` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `667452` <br>( 2.5x ) | `392992` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `536476` <br>( 3.1x ) | `392992` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `470988` <br>( 3.6x ) | `392992` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `438244` <br>( 3.9x ) | `392992` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `434156` <br>( 3.9x ) | `392992` <br>( 1.01 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-os-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `103371251` <br>( 0.4x ) | `472024` <br>( 0.933 ) | `134296` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `71824044` <br>( 0.6x ) | `477392` <br>( 0.944 ) | `134296` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `66662636` <br>( 0.7x ) | `477392` <br>( 0.944 ) | `134296` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `64210956` <br>( 0.7x ) | `477392` <br>( 0.944 ) | `134296` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `63178652` <br>( 0.7x ) | `477392` <br>( 0.944 ) | `134296` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `62762657` <br>( 0.7x ) | `477392` <br>( 0.944 ) | `134296` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `62730373` <br>( 0.7x ) | `477392` <br>( 0.944 ) | `134296` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `44945967` <br>( **Base** ) | `505952` <br>( **Base** ) | `134296` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `44760610` <br>( 1.0x ) | `504764` <br>( 0.998 ) | `134296` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `19334831` <br>( 2.3x ) | `515704` <br>( 1.019 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16459215` <br>( 2.7x ) | `515704` <br>( 1.019 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15081423` <br>( 3.0x ) | `515704` <br>( 1.019 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14580572` <br>( 3.1x ) | `515704` <br>( 1.019 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14374052` <br>( 3.1x ) | `515704` <br>( 1.019 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14363394` <br>( 3.1x ) | `515704` <br>( 1.019 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13385338` <br>( 3.4x ) | `506644` <br>( 1.001 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `10064338` <br>( 4.5x ) | `506644` <br>( 1.001 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8772910` <br>( 5.1x ) | `506644` <br>( 1.001 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8268920` <br>( 5.4x ) | `506644` <br>( 1.001 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8224540` <br>( 5.5x ) | `506644` <br>( 1.001 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8227929` <br>( 5.5x ) | `506644` <br>( 1.001 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `22209979` <br>( 2.0x ) | `514344` <br>( 1.017 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `19426235` <br>( 2.3x ) | `514344` <br>( 1.017 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `18094379` <br>( 2.5x ) | `514344` <br>( 1.017 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17593456` <br>( 2.6x ) | `514344` <br>( 1.017 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17386900` <br>( 2.6x ) | `514344` <br>( 1.017 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17376224` <br>( 2.6x ) | `514344` <br>( 1.017 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TFLM-LLVM-Os-spike_rv32_min.csv) to download the raw files for this benchmark.