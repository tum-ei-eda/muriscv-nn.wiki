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






## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -Os, Target: spike_rv32_min )



<a name="20241121-tflm-tflmi-gcc-os-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `174715201` <br>( 0.1x ) | `181844` <br>( 0.863 ) | `36196` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `174715201` <br>( 0.1x ) | `181844` <br>( 0.863 ) | `36196` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `174715201` <br>( 0.1x ) | `181844` <br>( 0.863 ) | `36196` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `174715201` <br>( 0.1x ) | `181844` <br>( 0.863 ) | `36196` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `174715201` <br>( 0.1x ) | `181844` <br>( 0.863 ) | `36196` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `174715201` <br>( 0.1x ) | `181844` <br>( 0.863 ) | `36196` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `174715201` <br>( 0.1x ) | `181844` <br>( 0.863 ) | `36196` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16670269` <br>( **Base** ) | `210680` <br>( **Base** ) | `36204` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `16552929` <br>( 1.0x ) | `210404` <br>( 0.999 ) | `36204` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `16670269` <br>( 1.0x ) | `210676` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16670269` <br>( 1.0x ) | `210676` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16670269` <br>( 1.0x ) | `210676` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16670269` <br>( 1.0x ) | `210676` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16670269` <br>( 1.0x ) | `210676` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16670269` <br>( 1.0x ) | `210676` <br>( 1.0 ) | `36204` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4127624` <br>( 4.0x ) | `212528` <br>( 1.009 ) | `36204` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2859568` <br>( 5.8x ) | `212528` <br>( 1.009 ) | `36204` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2170880` <br>( 7.7x ) | `212528` <br>( 1.009 ) | `36204` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2129168` <br>( 7.8x ) | `212528` <br>( 1.009 ) | `36204` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2129168` <br>( 7.8x ) | `212528` <br>( 1.009 ) | `36204` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `2132557` <br>( 7.8x ) | `212528` <br>( 1.009 ) | `36204` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `16552929` <br>( 1.0x ) | `210400` <br>( 0.999 ) | `36204` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16552929` <br>( 1.0x ) | `210400` <br>( 0.999 ) | `36204` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16552929` <br>( 1.0x ) | `210400` <br>( 0.999 ) | `36204` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16552929` <br>( 1.0x ) | `210400` <br>( 0.999 ) | `36204` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16552929` <br>( 1.0x ) | `210400` <br>( 0.999 ) | `36204` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `16552929` <br>( 1.0x ) | `210400` <br>( 0.999 ) | `36204` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-os-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `745817708` <br>( 0.1x ) | `223444` <br>( 0.921 ) | `68960` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `745817708` <br>( 0.1x ) | `223440` <br>( 0.921 ) | `68960` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `745817708` <br>( 0.1x ) | `223440` <br>( 0.921 ) | `68960` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `745817708` <br>( 0.1x ) | `223440` <br>( 0.921 ) | `68960` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `745817708` <br>( 0.1x ) | `223440` <br>( 0.921 ) | `68960` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `745817708` <br>( 0.1x ) | `223440` <br>( 0.921 ) | `68960` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `745817708` <br>( 0.1x ) | `223440` <br>( 0.921 ) | `68960` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81015562` <br>( **Base** ) | `242728` <br>( **Base** ) | `68952` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `78475039` <br>( 1.0x ) | `242344` <br>( 0.998 ) | `68952` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `81015562` <br>( 1.0x ) | `242720` <br>( 1.0 ) | `68952` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81015562` <br>( 1.0x ) | `242720` <br>( 1.0 ) | `68952` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81015562` <br>( 1.0x ) | `242720` <br>( 1.0 ) | `68952` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81015562` <br>( 1.0x ) | `242720` <br>( 1.0 ) | `68952` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81015562` <br>( 1.0x ) | `242720` <br>( 1.0 ) | `68952` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `81015562` <br>( 1.0x ) | `242720` <br>( 1.0 ) | `68952` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15485294` <br>( 5.2x ) | `245640` <br>( 1.012 ) | `68952` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9798286` <br>( 8.3x ) | `245640` <br>( 1.012 ) | `68952` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `7204638` <br>( 11.2x ) | `245640` <br>( 1.012 ) | `68952` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5939118` <br>( 13.6x ) | `245640` <br>( 1.012 ) | `68952` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4997427` <br>( 16.2x ) | `245640` <br>( 1.012 ) | `68952` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `4746900` <br>( 17.1x ) | `245640` <br>( 1.012 ) | `68952` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `78475039` <br>( 1.0x ) | `242336` <br>( 0.998 ) | `68952` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78475039` <br>( 1.0x ) | `242336` <br>( 0.998 ) | `68952` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78475039` <br>( 1.0x ) | `242336` <br>( 0.998 ) | `68952` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78475039` <br>( 1.0x ) | `242336` <br>( 0.998 ) | `68952` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78475039` <br>( 1.0x ) | `242336` <br>( 0.998 ) | `68952` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `78475039` <br>( 1.0x ) | `242336` <br>( 0.998 ) | `68952` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-os-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3106381` <br>( 0.6x ) | `372256` <br>( 0.981 ) | `19416` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `3106381` <br>( 0.6x ) | `372256` <br>( 0.981 ) | `19416` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3106381` <br>( 0.6x ) | `372256` <br>( 0.981 ) | `19416` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3106381` <br>( 0.6x ) | `372256` <br>( 0.981 ) | `19416` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3106381` <br>( 0.6x ) | `372256` <br>( 0.981 ) | `19416` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3106381` <br>( 0.6x ) | `372256` <br>( 0.981 ) | `19416` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3106381` <br>( 0.6x ) | `372256` <br>( 0.981 ) | `19416` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1788157` <br>( **Base** ) | `379288` <br>( **Base** ) | `19416` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `3140766` <br>( 0.6x ) | `379292` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `1788157` <br>( 1.0x ) | `379284` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1788157` <br>( 1.0x ) | `379284` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1788157` <br>( 1.0x ) | `379284` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1788157` <br>( 1.0x ) | `379284` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1788157` <br>( 1.0x ) | `379284` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1788157` <br>( 1.0x ) | `379284` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1947966` <br>( 0.9x ) | `380964` <br>( 1.004 ) | `19416` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1829598` <br>( 1.0x ) | `380964` <br>( 1.004 ) | `19416` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1770414` <br>( 1.0x ) | `380964` <br>( 1.004 ) | `19416` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1741158` <br>( 1.0x ) | `380964` <br>( 1.004 ) | `19416` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1737474` <br>( 1.0x ) | `380964` <br>( 1.004 ) | `19416` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `1735590` <br>( 1.0x ) | `380964` <br>( 1.004 ) | `19416` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `3140766` <br>( 0.6x ) | `379288` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3140766` <br>( 0.6x ) | `379288` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3140766` <br>( 0.6x ) | `379288` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3140766` <br>( 0.6x ) | `379288` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3140766` <br>( 0.6x ) | `379288` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `3140766` <br>( 0.6x ) | `379288` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-os-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `495282732` <br>( 0.1x ) | `455484` <br>( 0.94 ) | `134500` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `495282732` <br>( 0.1x ) | `455484` <br>( 0.94 ) | `134500` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `495282732` <br>( 0.1x ) | `455484` <br>( 0.94 ) | `134500` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `495282732` <br>( 0.1x ) | `455484` <br>( 0.94 ) | `134500` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `495282732` <br>( 0.1x ) | `455484` <br>( 0.94 ) | `134500` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `495282732` <br>( 0.1x ) | `455484` <br>( 0.94 ) | `134500` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `495282732` <br>( 0.1x ) | `455484` <br>( 0.94 ) | `134500` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49700105` <br>( **Base** ) | `484320` <br>( **Base** ) | `134508` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `50304647` <br>( 1.0x ) | `484044` <br>( 0.999 ) | `134508` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `49700105` <br>( 1.0x ) | `484316` <br>( 1.0 ) | `134508` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49700105` <br>( 1.0x ) | `484316` <br>( 1.0 ) | `134508` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49700105` <br>( 1.0x ) | `484316` <br>( 1.0 ) | `134508` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49700105` <br>( 1.0x ) | `484316` <br>( 1.0 ) | `134508` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49700105` <br>( 1.0x ) | `484316` <br>( 1.0 ) | `134508` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `49700105` <br>( 1.0x ) | `484316` <br>( 1.0 ) | `134508` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `13494714` <br>( 3.7x ) | `486168` <br>( 1.004 ) | `134508` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `10166086` <br>( 4.9x ) | `486168` <br>( 1.004 ) | `134508` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8876964` <br>( 5.6x ) | `486168` <br>( 1.004 ) | `134508` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8372465` <br>( 5.9x ) | `486168` <br>( 1.004 ) | `134508` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8323851` <br>( 6.0x ) | `486168` <br>( 1.004 ) | `134508` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8327240` <br>( 6.0x ) | `486168` <br>( 1.004 ) | `134508` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `50304647` <br>( 1.0x ) | `484040` <br>( 0.999 ) | `134508` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50304647` <br>( 1.0x ) | `484040` <br>( 0.999 ) | `134508` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50304647` <br>( 1.0x ) | `484040` <br>( 0.999 ) | `134508` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50304647` <br>( 1.0x ) | `484040` <br>( 0.999 ) | `134508` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50304647` <br>( 1.0x ) | `484040` <br>( 0.999 ) | `134508` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50304647` <br>( 1.0x ) | `484040` <br>( 0.999 ) | `134508` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TFLM-GCC-Os-spike_rv32_min.csv) to download the raw files for this benchmark.