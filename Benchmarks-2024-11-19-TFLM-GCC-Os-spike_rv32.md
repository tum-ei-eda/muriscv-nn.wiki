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






## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -Os, Target: spike_rv32 )



<a name="20241119-tflm-tflmi-gcc-os-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `174712306` <br>( 0.1x ) | `132180` <br>( 0.876 ) | `36140` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `174712294` <br>( 0.1x ) | `132186` <br>( 0.876 ) | `36140` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `174712294` <br>( 0.1x ) | `132186` <br>( 0.876 ) | `36140` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `174712294` <br>( 0.1x ) | `132186` <br>( 0.876 ) | `36140` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `174712294` <br>( 0.1x ) | `132186` <br>( 0.876 ) | `36140` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `174712294` <br>( 0.1x ) | `132186` <br>( 0.876 ) | `36140` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `174712294` <br>( 0.1x ) | `132186` <br>( 0.876 ) | `36140` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `16660068` <br>( **Base** ) | `150858` <br>( **Base** ) | `36148` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `16537596` <br>( 1.0x ) | `150710` <br>( 0.999 ) | `36148` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `16660068` <br>( 1.0x ) | `150858` <br>( 1.0 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16660068` <br>( 1.0x ) | `150858` <br>( 1.0 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16660068` <br>( 1.0x ) | `150858` <br>( 1.0 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16660068` <br>( 1.0x ) | `150858` <br>( 1.0 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16660068` <br>( 1.0x ) | `150858` <br>( 1.0 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16660068` <br>( 1.0x ) | `150858` <br>( 1.0 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4117424` <br>( 4.0x ) | `152574` <br>( 1.011 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2849368` <br>( 5.8x ) | `152574` <br>( 1.011 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2160680` <br>( 7.7x ) | `152574` <br>( 1.011 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2118968` <br>( 7.9x ) | `152574` <br>( 1.011 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2118968` <br>( 7.9x ) | `152574` <br>( 1.011 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2122357` <br>( 7.8x ) | `152574` <br>( 1.011 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `16537596` <br>( 1.0x ) | `150710` <br>( 0.999 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16537596` <br>( 1.0x ) | `150710` <br>( 0.999 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16537596` <br>( 1.0x ) | `150710` <br>( 0.999 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16537596` <br>( 1.0x ) | `150710` <br>( 0.999 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16537596` <br>( 1.0x ) | `150710` <br>( 0.999 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16537596` <br>( 1.0x ) | `150710` <br>( 0.999 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241119-tflm-tflmi-gcc-os-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `745812529` <br>( 0.1x ) | `172688` <br>( 0.932 ) | `68904` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `745812529` <br>( 0.1x ) | `172704` <br>( 0.932 ) | `68904` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `745812529` <br>( 0.1x ) | `172704` <br>( 0.932 ) | `68904` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `745812529` <br>( 0.1x ) | `172704` <br>( 0.932 ) | `68904` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `745812529` <br>( 0.1x ) | `172704` <br>( 0.932 ) | `68904` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `745812529` <br>( 0.1x ) | `172704` <br>( 0.932 ) | `68904` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `745812529` <br>( 0.1x ) | `172704` <br>( 0.932 ) | `68904` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `81003528` <br>( **Base** ) | `185254` <br>( **Base** ) | `68896` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `78464903` <br>( 1.0x ) | `184994` <br>( 0.999 ) | `68896` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `81003528` <br>( 1.0x ) | `185280` <br>( 1.0 ) | `68896` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `81003528` <br>( 1.0x ) | `185280` <br>( 1.0 ) | `68896` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `81003528` <br>( 1.0x ) | `185280` <br>( 1.0 ) | `68896` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `81003528` <br>( 1.0x ) | `185280` <br>( 1.0 ) | `68896` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `81003528` <br>( 1.0x ) | `185280` <br>( 1.0 ) | `68896` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `81003528` <br>( 1.0x ) | `185280` <br>( 1.0 ) | `68896` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15480213` <br>( 5.2x ) | `187806` <br>( 1.014 ) | `68896` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9793205` <br>( 8.3x ) | `187806` <br>( 1.014 ) | `68896` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7199557` <br>( 11.3x ) | `187806` <br>( 1.014 ) | `68896` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5934037` <br>( 13.7x ) | `187806` <br>( 1.014 ) | `68896` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4992346` <br>( 16.2x ) | `187806` <br>( 1.014 ) | `68896` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4741819` <br>( 17.1x ) | `187806` <br>( 1.014 ) | `68896` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `78464903` <br>( 1.0x ) | `185020` <br>( 0.999 ) | `68896` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `78464903` <br>( 1.0x ) | `185020` <br>( 0.999 ) | `68896` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `78464903` <br>( 1.0x ) | `185020` <br>( 0.999 ) | `68896` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `78464903` <br>( 1.0x ) | `185020` <br>( 0.999 ) | `68896` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `78464903` <br>( 1.0x ) | `185020` <br>( 0.999 ) | `68896` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `78464903` <br>( 1.0x ) | `185020` <br>( 0.999 ) | `68896` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241119-tflm-tflmi-gcc-os-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3106421` <br>( 0.6x ) | `333552` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `3106421` <br>( 0.6x ) | `333558` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3106421` <br>( 0.6x ) | `333558` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3106421` <br>( 0.6x ) | `333558` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3106421` <br>( 0.6x ) | `333558` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3106421` <br>( 0.6x ) | `333558` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3106421` <br>( 0.6x ) | `333558` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1777790` <br>( **Base** ) | `337930` <br>( **Base** ) | `19424` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `3130430` <br>( 0.6x ) | `337932` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `1777790` <br>( 1.0x ) | `337930` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1777790` <br>( 1.0x ) | `337930` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1777790` <br>( 1.0x ) | `337930` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1777790` <br>( 1.0x ) | `337930` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1777790` <br>( 1.0x ) | `337930` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1777790` <br>( 1.0x ) | `337930` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1942762` <br>( 0.9x ) | `339476` <br>( 1.005 ) | `19424` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1824394` <br>( 1.0x ) | `339476` <br>( 1.005 ) | `19424` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1765210` <br>( 1.0x ) | `339476` <br>( 1.005 ) | `19424` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1735954` <br>( 1.0x ) | `339476` <br>( 1.005 ) | `19424` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1732270` <br>( 1.0x ) | `339476` <br>( 1.005 ) | `19424` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1730386` <br>( 1.0x ) | `339476` <br>( 1.005 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3130430` <br>( 0.6x ) | `337932` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3130430` <br>( 0.6x ) | `337932` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3130430` <br>( 0.6x ) | `337932` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3130430` <br>( 0.6x ) | `337932` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3130430` <br>( 0.6x ) | `337932` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3130430` <br>( 0.6x ) | `337932` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241119-tflm-tflmi-gcc-os-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `495272719` <br>( 0.1x ) | `405822` <br>( 0.956 ) | `134444` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `495272719` <br>( 0.1x ) | `405828` <br>( 0.956 ) | `134444` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `495272719` <br>( 0.1x ) | `405828` <br>( 0.956 ) | `134444` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `495272719` <br>( 0.1x ) | `405828` <br>( 0.956 ) | `134444` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `495272719` <br>( 0.1x ) | `405828` <br>( 0.956 ) | `134444` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `495272719` <br>( 0.1x ) | `405828` <br>( 0.956 ) | `134444` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `495272719` <br>( 0.1x ) | `405828` <br>( 0.956 ) | `134444` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `49690025` <br>( **Base** ) | `424500` <br>( **Base** ) | `134452` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `50294442` <br>( 1.0x ) | `424352` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `49690025` <br>( 1.0x ) | `424500` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49690025` <br>( 1.0x ) | `424500` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49690025` <br>( 1.0x ) | `424500` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49690025` <br>( 1.0x ) | `424500` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49690025` <br>( 1.0x ) | `424500` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `49690025` <br>( 1.0x ) | `424500` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13489800` <br>( 3.7x ) | `426216` <br>( 1.004 ) | `134452` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10161172` <br>( 4.9x ) | `426216` <br>( 1.004 ) | `134452` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8872050` <br>( 5.6x ) | `426216` <br>( 1.004 ) | `134452` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8367551` <br>( 5.9x ) | `426216` <br>( 1.004 ) | `134452` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8318937` <br>( 6.0x ) | `426216` <br>( 1.004 ) | `134452` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8322326` <br>( 6.0x ) | `426216` <br>( 1.004 ) | `134452` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `50294442` <br>( 1.0x ) | `424352` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `50294442` <br>( 1.0x ) | `424352` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `50294442` <br>( 1.0x ) | `424352` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `50294442` <br>( 1.0x ) | `424352` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `50294442` <br>( 1.0x ) | `424352` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `50294442` <br>( 1.0x ) | `424352` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-19-TFLM-GCC-Os-spike_rv32.csv) to download the raw files for this benchmark.