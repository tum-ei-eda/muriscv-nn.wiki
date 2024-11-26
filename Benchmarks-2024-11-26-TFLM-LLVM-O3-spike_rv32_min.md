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






## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -O3, Target: spike_rv32_min )



<a name="20241126-tflm-tflmi-llvm-o3-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `38350906.0` <br>( 0.4x ) | `216580` <br>( 0.888 ) | `35992` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `28469325.0` <br>( 0.5x ) | `231876` <br>( 0.951 ) | `35992` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `27066902.0` <br>( 0.6x ) | `232124` <br>( 0.952 ) | `35992` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `26357172.0` <br>( 0.6x ) | `232412` <br>( 0.953 ) | `35992` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `26005377.0` <br>( 0.6x ) | `232692` <br>( 0.954 ) | `35992` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `41851929.0` <br>( 0.4x ) | `232912` <br>( 0.955 ) | `35992` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `41857724.0` <br>( 0.4x ) | `233204` <br>( 0.956 ) | `35992` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15093474.0` <br>( **Base** ) | `243892` <br>( **Base** ) | `35992` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `14891253.0` <br>( 1.0x ) | `243580` <br>( 0.999 ) | `35992` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `5361901.0` <br>( 2.8x ) | `262116` <br>( 1.075 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4937729.0` <br>( 3.1x ) | `262328` <br>( 1.076 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `262576` <br>( 1.077 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5354836.0` <br>( 2.8x ) | `262724` <br>( 1.077 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13818054.0` <br>( 1.1x ) | `262832` <br>( 1.078 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13818187.0` <br>( 1.1x ) | `262944` <br>( 1.078 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `246412` <br>( 1.01 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2827806.0` <br>( 5.3x ) | `246452` <br>( 1.01 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2150496.0` <br>( 7.0x ) | `246476` <br>( 1.011 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2109594.0` <br>( 7.2x ) | `246520` <br>( 1.011 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2110015.0` <br>( 7.2x ) | `246520` <br>( 1.011 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2110340.0` <br>( 7.2x ) | `246520` <br>( 1.011 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `6411255.0` <br>( 2.4x ) | `263036` <br>( 1.078 ) | `35992` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5445489.0` <br>( 2.8x ) | `263124` <br>( 1.079 ) | `35992` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `263372` <br>( 1.08 ) | `35992` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `6183777.0` <br>( 2.4x ) | `263520` <br>( 1.08 ) | `35992` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14649707.0` <br>( 1.0x ) | `263580` <br>( 1.081 ) | `35992` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `14649840.0` <br>( 1.0x ) | `263692` <br>( 1.081 ) | `35992` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-o3-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `119733118.0` <br>( 0.5x ) | `256904` <br>( 0.936 ) | `68760` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `-` <br>( ?x ) | `273960` <br>( 0.998 ) | `68760` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `274276` <br>( 0.999 ) | `68760` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `274744` <br>( 1.0 ) | `68760` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `275144` <br>( 1.002 ) | `68760` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `122971099.0` <br>( 0.5x ) | `275484` <br>( 1.003 ) | `68760` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `122987184.0` <br>( 0.5x ) | `276128` <br>( 1.006 ) | `68760` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `56130322.0` <br>( **Base** ) | `274612` <br>( **Base** ) | `68760` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72325671.0` <br>( 0.8x ) | `274100` <br>( 0.998 ) | `68760` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `296812` <br>( 1.081 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `297064` <br>( 1.082 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `297552` <br>( 1.084 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `297844` <br>( 1.085 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `298096` <br>( 1.086 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `298592` <br>( 1.087 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15167033.0` <br>( 3.7x ) | `277708` <br>( 1.011 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9584265.0` <br>( 5.9x ) | `277740` <br>( 1.011 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `7038621.0` <br>( 8.0x ) | `277764` <br>( 1.011 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `277808` <br>( 1.012 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `277808` <br>( 1.012 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `277808` <br>( 1.012 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `296012` <br>( 1.078 ) | `68760` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `296264` <br>( 1.079 ) | `68760` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `296752` <br>( 1.081 ) | `68760` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `297044` <br>( 1.082 ) | `68760` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `297296` <br>( 1.083 ) | `68760` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `297792` <br>( 1.084 ) | `68760` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-o3-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2809616.0` <br>( 0.6x ) | `386588` <br>( 0.98 ) | `19336` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `-` <br>( ?x ) | `390488` <br>( 0.989 ) | `19336` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `390580` <br>( 0.99 ) | `19336` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `390712` <br>( 0.99 ) | `19336` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `390872` <br>( 0.99 ) | `19336` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `390972` <br>( 0.991 ) | `19336` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `391104` <br>( 0.991 ) | `19336` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1694664.0` <br>( **Base** ) | `394668` <br>( **Base** ) | `19336` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `3043955.0` <br>( 0.6x ) | `394672` <br>( 1.0 ) | `19336` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `400332` <br>( 1.014 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `400396` <br>( 1.015 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `400492` <br>( 1.015 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `400608` <br>( 1.015 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `400668` <br>( 1.015 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `400744` <br>( 1.015 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1947290.0` <br>( 0.9x ) | `396252` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1830610.0` <br>( 0.9x ) | `396232` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1772270.0` <br>( 1.0x ) | `396240` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1743424.0` <br>( 1.0x ) | `396300` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1739793.0` <br>( 1.0x ) | `396300` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1737937.0` <br>( 1.0x ) | `396300` <br>( 1.004 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `400336` <br>( 1.014 ) | `19336` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `400400` <br>( 1.015 ) | `19336` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `400496` <br>( 1.015 ) | `19336` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `400612` <br>( 1.015 ) | `19336` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `400672` <br>( 1.015 ) | `19336` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `400748` <br>( 1.015 ) | `19336` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-o3-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `101120758.0` <br>( 0.4x ) | `490220` <br>( 0.947 ) | `134296` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `-` <br>( ?x ) | `505516` <br>( 0.977 ) | `134296` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `505764` <br>( 0.977 ) | `134296` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `506052` <br>( 0.978 ) | `134296` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `506332` <br>( 0.978 ) | `134296` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `506552` <br>( 0.979 ) | `134296` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `506844` <br>( 0.979 ) | `134296` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45136117.0` <br>( **Base** ) | `517532` <br>( **Base** ) | `134296` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `44714827.0` <br>( 1.0x ) | `517220` <br>( 0.999 ) | `134296` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `535756` <br>( 1.035 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `535968` <br>( 1.036 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `536216` <br>( 1.036 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `536364` <br>( 1.036 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `536472` <br>( 1.037 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `536584` <br>( 1.037 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13254981.0` <br>( 3.4x ) | `520052` <br>( 1.005 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9933987.0` <br>( 4.5x ) | `520092` <br>( 1.005 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8642608.0` <br>( 5.2x ) | `520116` <br>( 1.005 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8138670.0` <br>( 5.5x ) | `520160` <br>( 1.005 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8091343.0` <br>( 5.6x ) | `520160` <br>( 1.005 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8091668.0` <br>( 5.6x ) | `520160` <br>( 1.005 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `536676` <br>( 1.037 ) | `134296` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `536764` <br>( 1.037 ) | `134296` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `537012` <br>( 1.038 ) | `134296` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `537160` <br>( 1.038 ) | `134296` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `537220` <br>( 1.038 ) | `134296` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `537332` <br>( 1.038 ) | `134296` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TFLM-LLVM-O3-spike_rv32_min.csv) to download the raw files for this benchmark.