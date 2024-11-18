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

- MLonMCU : default

- TFLM :  default



- Spike : default
- Spike PK : default



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -Os, Target: spike )



<a name="20241117-tflm-tflmi-gcc-os-spike-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `174712306` <br>( **Base** ) | `132180` <br>( **Base** ) | `36140` <br>( **Base** ) | 128 | TFLM | Reference | RV32GC | False | - |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4117424` <br>( 42.4x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2849368` <br>( 61.3x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2160680` <br>( 80.9x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2118968` <br>( 82.5x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2118968` <br>( 82.5x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2122357` <br>( 82.3x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `174712306` <br>( 1.0x ) | `132180` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4117424` <br>( 42.4x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2849368` <br>( 61.3x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2160680` <br>( 80.9x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2118968` <br>( 82.5x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2118968` <br>( 82.5x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2122357` <br>( 82.3x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `174712306` <br>( 1.0x ) | `132180` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4117424` <br>( 42.4x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2849368` <br>( 61.3x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2160680` <br>( 80.9x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2118968` <br>( 82.5x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2118968` <br>( 82.5x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2122357` <br>( 82.3x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `174712306` <br>( 1.0x ) | `132180` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GC | False | - |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `174712294` <br>( 1.0x ) | `132186` <br>( 1.0 ) | `36140` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GC | False | - |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `16660068` <br>( 10.5x ) | `150858` <br>( 1.141 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `4117424` <br>( 42.4x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2849368` <br>( 61.3x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2160680` <br>( 80.9x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2118968` <br>( 82.5x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2118968` <br>( 82.5x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `2122357` <br>( 82.3x ) | `152574` <br>( 1.154 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |








## Original data

Click [here](Benchmarks-2024-11-17-TFLM-GCC-Os-SpikeRV32.csv) to download the raw files for this benchmark.