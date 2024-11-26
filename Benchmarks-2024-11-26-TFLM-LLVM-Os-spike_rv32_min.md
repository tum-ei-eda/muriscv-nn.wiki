## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)
  - Spike : `eb0a3e2b0a7c57522928be39de95cd9f8c6dc636`
  - Spike PK : `fix-gcc14-rvv`


### Toolchains


- RISC-V GCC:
  - **Scalar:** `riscv32-unknown-elf-gcc (g8b4bb54e6c4) 14.2.1 20241118`
  - **Vector:** `riscv32-unknown-elf-gcc (g8b4bb54e6c4) 14.2.1 20241118`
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



<a name="20241126-tflm-tflmi-llvm-os-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `39232601.0` <br>( 0.4x ) | `202416` <br>( 0.856 ) | `35992` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `33275950.0` <br>( 0.5x ) | `208396` <br>( 0.882 ) | `35992` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `31483286.0` <br>( 0.5x ) | `208380` <br>( 0.882 ) | `35992` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `208684` <br>( 0.883 ) | `35992` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `30133659.0` <br>( 0.5x ) | `209024` <br>( 0.884 ) | `35992` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `30134089.0` <br>( 0.5x ) | `209228` <br>( 0.885 ) | `35992` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `30134050.0` <br>( 0.5x ) | `209432` <br>( 0.886 ) | `35992` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15024169.0` <br>( **Base** ) | `236344` <br>( **Base** ) | `35992` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `14914746.0` <br>( 1.0x ) | `235156` <br>( 0.995 ) | `35992` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `6087854.0` <br>( 2.5x ) | `246468` <br>( 1.043 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5081221.0` <br>( 3.0x ) | `246416` <br>( 1.043 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4581047.0` <br>( 3.3x ) | `246552` <br>( 1.043 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4288945.0` <br>( 3.5x ) | `246776` <br>( 1.044 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4288852.0` <br>( 3.5x ) | `246872` <br>( 1.045 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4286501.0` <br>( 3.5x ) | `246968` <br>( 1.045 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4103590.0` <br>( 3.7x ) | `237520` <br>( 1.005 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2848612.0` <br>( 5.3x ) | `237412` <br>( 1.005 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2166149.0` <br>( 6.9x ) | `237408` <br>( 1.005 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2130388.0` <br>( 7.1x ) | `237460` <br>( 1.005 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2130809.0` <br>( 7.1x ) | `237460` <br>( 1.005 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2131134.0` <br>( 7.0x ) | `237460` <br>( 1.005 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `6842130.0` <br>( 2.2x ) | `245108` <br>( 1.037 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5580208.0` <br>( 2.7x ) | `244920` <br>( 1.036 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5097433.0` <br>( 2.9x ) | `245056` <br>( 1.037 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `245280` <br>( 1.038 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4824122.0` <br>( 3.1x ) | `245376` <br>( 1.038 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4824887.0` <br>( 3.1x ) | `245472` <br>( 1.039 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-os-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `120988348.0` <br>( 0.5x ) | `245320` <br>( 0.916 ) | `68760` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `-` <br>( ?x ) | `251104` <br>( 0.937 ) | `68760` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `251176` <br>( 0.937 ) | `68760` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `251680` <br>( 0.939 ) | `68760` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `252140` <br>( 0.941 ) | `68760` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `252464` <br>( 0.942 ) | `68760` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `252788` <br>( 0.943 ) | `68760` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `56266438.0` <br>( **Base** ) | `267936` <br>( **Base** ) | `68760` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72492194.0` <br>( 0.8x ) | `267072` <br>( 0.997 ) | `68760` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `278612` <br>( 1.04 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `278616` <br>( 1.04 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `278992` <br>( 1.041 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `279360` <br>( 1.043 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `279600` <br>( 1.044 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `279840` <br>( 1.044 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15270545.0` <br>( 3.7x ) | `270228` <br>( 1.009 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9687783.0` <br>( 5.8x ) | `270128` <br>( 1.008 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `7142289.0` <br>( 7.9x ) | `270124` <br>( 1.008 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5900248.0` <br>( 9.5x ) | `270176` <br>( 1.008 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4972641.0` <br>( 11.3x ) | `270176` <br>( 1.008 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4721620.0` <br>( 11.9x ) | `270176` <br>( 1.008 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `277008` <br>( 1.034 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `277012` <br>( 1.034 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `277388` <br>( 1.035 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `277756` <br>( 1.037 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `277996` <br>( 1.038 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `278236` <br>( 1.038 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-os-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2797784.0` <br>( 0.6x ) | `384944` <br>( 0.979 ) | `19336` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `-` <br>( ?x ) | `387420` <br>( 0.985 ) | `19336` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `387320` <br>( 0.985 ) | `19336` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `387452` <br>( 0.985 ) | `19336` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `387672` <br>( 0.986 ) | `19336` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `387756` <br>( 0.986 ) | `19336` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `387840` <br>( 0.986 ) | `19336` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1700249.0` <br>( **Base** ) | `393160` <br>( **Base** ) | `19336` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `3052881.0` <br>( 0.6x ) | `393164` <br>( 1.0 ) | `19336` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `397540` <br>( 1.011 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `397412` <br>( 1.011 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `397488` <br>( 1.011 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `397672` <br>( 1.011 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `397720` <br>( 1.012 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `397768` <br>( 1.012 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1945586.0` <br>( 0.9x ) | `395372` <br>( 1.006 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1828906.0` <br>( 0.9x ) | `395276` <br>( 1.005 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1770566.0` <br>( 1.0x ) | `395284` <br>( 1.005 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1741720.0` <br>( 1.0x ) | `395344` <br>( 1.006 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1738089.0` <br>( 1.0x ) | `395344` <br>( 1.006 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1736233.0` <br>( 1.0x ) | `395344` <br>( 1.006 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `397544` <br>( 1.011 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `397416` <br>( 1.011 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `397492` <br>( 1.011 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `397676` <br>( 1.011 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `397724` <br>( 1.012 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `397772` <br>( 1.012 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-os-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `103372570.0` <br>( 0.4x ) | `476056` <br>( 0.933 ) | `134296` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `-` <br>( ?x ) | `482036` <br>( 0.945 ) | `134296` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `482020` <br>( 0.945 ) | `134296` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `482324` <br>( 0.946 ) | `134296` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `482664` <br>( 0.946 ) | `134296` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `482868` <br>( 0.947 ) | `134296` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `483072` <br>( 0.947 ) | `134296` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `44946617.0` <br>( **Base** ) | `509984` <br>( **Base** ) | `134296` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `44831241.0` <br>( 1.0x ) | `508796` <br>( 0.998 ) | `134296` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `520108` <br>( 1.02 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `520056` <br>( 1.02 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `520192` <br>( 1.02 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `520416` <br>( 1.02 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `520512` <br>( 1.021 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `520608` <br>( 1.021 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13391092.0` <br>( 3.4x ) | `511160` <br>( 1.002 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `10070110.0` <br>( 4.5x ) | `511052` <br>( 1.002 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8778682.0` <br>( 5.1x ) | `511048` <br>( 1.002 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8274774.0` <br>( 5.4x ) | `511100` <br>( 1.002 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8227414.0` <br>( 5.5x ) | `511100` <br>( 1.002 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8227733.0` <br>( 5.5x ) | `511100` <br>( 1.002 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `518748` <br>( 1.017 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `518560` <br>( 1.017 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `518696` <br>( 1.017 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `518920` <br>( 1.018 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `519016` <br>( 1.018 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `519112` <br>( 1.018 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TFLM-LLVM-Os-spike_rv32_min.csv) to download the raw files for this benchmark.