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






## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -Os, Target: spike_rv64 )



<a name="20241119-tflm-tflmi-gcc-os-spike_rv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `165487704` <br>( 0.1x ) | `129074` <br>( 0.863 ) | `38376` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `165487704` <br>( 0.1x ) | `129076` <br>( 0.863 ) | `38376` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `165487704` <br>( 0.1x ) | `129076` <br>( 0.863 ) | `38376` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `165487704` <br>( 0.1x ) | `129076` <br>( 0.863 ) | `38376` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `165487704` <br>( 0.1x ) | `129076` <br>( 0.863 ) | `38376` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `165487704` <br>( 0.1x ) | `129076` <br>( 0.863 ) | `38376` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `165487704` <br>( 0.1x ) | `129076` <br>( 0.863 ) | `38376` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `18655014` <br>( **Base** ) | `149502` <br>( **Base** ) | `38384` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `18613814` <br>( 1.0x ) | `149242` <br>( 0.998 ) | `38384` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `18665491` <br>( 1.0x ) | `150340` <br>( 1.006 ) | `38384` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `18665491` <br>( 1.0x ) | `150340` <br>( 1.006 ) | `38384` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `18665491` <br>( 1.0x ) | `150340` <br>( 1.006 ) | `38384` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `18665491` <br>( 1.0x ) | `150340` <br>( 1.006 ) | `38384` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `18665491` <br>( 1.0x ) | `150340` <br>( 1.006 ) | `38384` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `18665491` <br>( 1.0x ) | `150340` <br>( 1.006 ) | `38384` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `4190488` <br>( 4.5x ) | `151002` <br>( 1.01 ) | `38384` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2919968` <br>( 6.4x ) | `151002` <br>( 1.01 ) | `38384` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2230048` <br>( 8.4x ) | `151002` <br>( 1.01 ) | `38384` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2187720` <br>( 8.5x ) | `151002` <br>( 1.01 ) | `38384` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2187720` <br>( 8.5x ) | `151002` <br>( 1.01 ) | `38384` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2189585` <br>( 8.5x ) | `151002` <br>( 1.01 ) | `38384` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `18614047` <br>( 1.0x ) | `150080` <br>( 1.004 ) | `38384` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18614047` <br>( 1.0x ) | `150080` <br>( 1.004 ) | `38384` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18614047` <br>( 1.0x ) | `150080` <br>( 1.004 ) | `38384` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18614047` <br>( 1.0x ) | `150080` <br>( 1.004 ) | `38384` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18614047` <br>( 1.0x ) | `150080` <br>( 1.004 ) | `38384` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18614047` <br>( 1.0x ) | `150080` <br>( 1.004 ) | `38384` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241119-tflm-tflmi-gcc-os-spike_rv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `696989466` <br>( 0.1x ) | `169550` <br>( 0.927 ) | `71144` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `696989450` <br>( 0.1x ) | `169544` <br>( 0.927 ) | `71144` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `696989450` <br>( 0.1x ) | `169544` <br>( 0.927 ) | `71144` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `696989450` <br>( 0.1x ) | `169544` <br>( 0.927 ) | `71144` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `696989450` <br>( 0.1x ) | `169544` <br>( 0.927 ) | `71144` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `696989450` <br>( 0.1x ) | `169544` <br>( 0.927 ) | `71144` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `696989450` <br>( 0.1x ) | `169544` <br>( 0.927 ) | `71144` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `88720235` <br>( **Base** ) | `182956` <br>( **Base** ) | `71128` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `78425875` <br>( 1.1x ) | `182700` <br>( 0.999 ) | `71128` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `88715346` <br>( 1.0x ) | `183522` <br>( 1.003 ) | `71128` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `88715346` <br>( 1.0x ) | `183522` <br>( 1.003 ) | `71128` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `88715346` <br>( 1.0x ) | `183522` <br>( 1.003 ) | `71128` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `88715346` <br>( 1.0x ) | `183522` <br>( 1.003 ) | `71128` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `88715346` <br>( 1.0x ) | `183522` <br>( 1.003 ) | `71128` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `88715346` <br>( 1.0x ) | `183522` <br>( 1.003 ) | `71128` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15636328` <br>( 5.7x ) | `185420` <br>( 1.013 ) | `71128` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `9955144` <br>( 8.9x ) | `185420` <br>( 1.013 ) | `71128` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `7364408` <br>( 12.0x ) | `185420` <br>( 1.013 ) | `71128` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `6102209` <br>( 14.5x ) | `185420` <br>( 1.013 ) | `71128` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5157857` <br>( 17.2x ) | `185420` <br>( 1.013 ) | `71128` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4906170` <br>( 18.1x ) | `185420` <br>( 1.013 ) | `71128` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `78415864` <br>( 1.1x ) | `183266` <br>( 1.002 ) | `71128` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78415864` <br>( 1.1x ) | `183266` <br>( 1.002 ) | `71128` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78415864` <br>( 1.1x ) | `183266` <br>( 1.002 ) | `71128` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78415864` <br>( 1.1x ) | `183266` <br>( 1.002 ) | `71128` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78415864` <br>( 1.1x ) | `183266` <br>( 1.002 ) | `71128` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `78415864` <br>( 1.1x ) | `183266` <br>( 1.002 ) | `71128` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241119-tflm-tflmi-gcc-os-spike_rv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3872016` <br>( 0.5x ) | `329922` <br>( 0.985 ) | `21504` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `3872016` <br>( 0.5x ) | `329914` <br>( 0.985 ) | `21504` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `3872016` <br>( 0.5x ) | `329914` <br>( 0.985 ) | `21504` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `3872016` <br>( 0.5x ) | `329914` <br>( 0.985 ) | `21504` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `3872016` <br>( 0.5x ) | `329914` <br>( 0.985 ) | `21504` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `3872016` <br>( 0.5x ) | `329914` <br>( 0.985 ) | `21504` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `3872016` <br>( 0.5x ) | `329914` <br>( 0.985 ) | `21504` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `1948441` <br>( **Base** ) | `334778` <br>( **Base** ) | `21504` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `3564896` <br>( 0.5x ) | `334782` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `1948531` <br>( 1.0x ) | `334810` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1948531` <br>( 1.0x ) | `334810` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1948531` <br>( 1.0x ) | `334810` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1948531` <br>( 1.0x ) | `334810` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1948531` <br>( 1.0x ) | `334810` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1948531` <br>( 1.0x ) | `334810` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `2201640` <br>( 0.9x ) | `336194` <br>( 1.004 ) | `21504` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2083272` <br>( 0.9x ) | `336194` <br>( 1.004 ) | `21504` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2024088` <br>( 1.0x ) | `336194` <br>( 1.004 ) | `21504` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1994832` <br>( 1.0x ) | `336194` <br>( 1.004 ) | `21504` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1991148` <br>( 1.0x ) | `336194` <br>( 1.004 ) | `21504` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1989264` <br>( 1.0x ) | `336194` <br>( 1.004 ) | `21504` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `3564986` <br>( 0.5x ) | `334814` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `3564986` <br>( 0.5x ) | `334814` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `3564986` <br>( 0.5x ) | `334814` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `3564986` <br>( 0.5x ) | `334814` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `3564986` <br>( 0.5x ) | `334814` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `3564986` <br>( 0.5x ) | `334814` <br>( 1.0 ) | `21504` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241119-tflm-tflmi-gcc-os-spike_rv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `466677307` <br>( 0.1x ) | `402716` <br>( 0.952 ) | `136680` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `466677307` <br>( 0.1x ) | `402718` <br>( 0.952 ) | `136680` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `466677307` <br>( 0.1x ) | `402718` <br>( 0.952 ) | `136680` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `466677307` <br>( 0.1x ) | `402718` <br>( 0.952 ) | `136680` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `466677307` <br>( 0.1x ) | `402718` <br>( 0.952 ) | `136680` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `466677307` <br>( 0.1x ) | `402718` <br>( 0.952 ) | `136680` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `466677307` <br>( 0.1x ) | `402718` <br>( 0.952 ) | `136680` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `55398883` <br>( **Base** ) | `423144` <br>( **Base** ) | `136688` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `56360935` <br>( 1.0x ) | `422884` <br>( 0.999 ) | `136688` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `55403599` <br>( 1.0x ) | `423982` <br>( 1.002 ) | `136688` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `55403599` <br>( 1.0x ) | `423982` <br>( 1.002 ) | `136688` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `55403599` <br>( 1.0x ) | `423982` <br>( 1.002 ) | `136688` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `55403599` <br>( 1.0x ) | `423982` <br>( 1.002 ) | `136688` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `55403599` <br>( 1.0x ) | `423982` <br>( 1.002 ) | `136688` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `55403599` <br>( 1.0x ) | `423982` <br>( 1.002 ) | `136688` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13887867` <br>( 4.0x ) | `424644` <br>( 1.004 ) | `136688` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `10553803` <br>( 5.2x ) | `424644` <br>( 1.004 ) | `136688` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `9262323` <br>( 6.0x ) | `424644` <br>( 1.004 ) | `136688` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8757095` <br>( 6.3x ) | `424644` <br>( 1.004 ) | `136688` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8708229` <br>( 6.4x ) | `424644` <br>( 1.004 ) | `136688` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8710094` <br>( 6.4x ) | `424644` <br>( 1.004 ) | `136688` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `56366747` <br>( 1.0x ) | `423722` <br>( 1.001 ) | `136688` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `56366747` <br>( 1.0x ) | `423722` <br>( 1.001 ) | `136688` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `56366747` <br>( 1.0x ) | `423722` <br>( 1.001 ) | `136688` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `56366747` <br>( 1.0x ) | `423722` <br>( 1.001 ) | `136688` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `56366747` <br>( 1.0x ) | `423722` <br>( 1.001 ) | `136688` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `56366747` <br>( 1.0x ) | `423722` <br>( 1.001 ) | `136688` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-19-TFLM-GCC-Os-spike_rv64.csv) to download the raw files for this benchmark.