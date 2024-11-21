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






## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -O3, Target: spike_rv32 )



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `53179108` <br>( 0.3x ) | `145608` <br>( 0.817 ) | `36144` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `53179108` <br>( 0.3x ) | `145640` <br>( 0.817 ) | `36144` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `53179108` <br>( 0.3x ) | `145640` <br>( 0.817 ) | `36144` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `53179108` <br>( 0.3x ) | `145640` <br>( 0.817 ) | `36144` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `53179108` <br>( 0.3x ) | `145640` <br>( 0.817 ) | `36144` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `53179108` <br>( 0.3x ) | `145640` <br>( 0.817 ) | `36144` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `53179108` <br>( 0.3x ) | `145640` <br>( 0.817 ) | `36144` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15403031` <br>( **Base** ) | `178306` <br>( **Base** ) | `36160` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `15216243` <br>( 1.0x ) | `175044` <br>( 0.982 ) | `36160` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `15403035` <br>( 1.0x ) | `178354` <br>( 1.0 ) | `36160` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15403035` <br>( 1.0x ) | `178354` <br>( 1.0 ) | `36160` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15403035` <br>( 1.0x ) | `178354` <br>( 1.0 ) | `36160` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15403035` <br>( 1.0x ) | `178354` <br>( 1.0 ) | `36160` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15403035` <br>( 1.0x ) | `178354` <br>( 1.0 ) | `36160` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15403035` <br>( 1.0x ) | `178354` <br>( 1.0 ) | `36160` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `7403111` <br>( 2.1x ) | `179942` <br>( 1.009 ) | `36160` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5218005` <br>( 3.0x ) | `179942` <br>( 1.009 ) | `36160` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3743759` <br>( 4.1x ) | `179942` <br>( 1.009 ) | `36160` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3706167` <br>( 4.2x ) | `179942` <br>( 1.009 ) | `36160` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3709556` <br>( 4.2x ) | `179942` <br>( 1.009 ) | `36160` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3712945` <br>( 4.1x ) | `179942` <br>( 1.009 ) | `36160` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `15216247` <br>( 1.0x ) | `175092` <br>( 0.982 ) | `36160` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `15216247` <br>( 1.0x ) | `175092` <br>( 0.982 ) | `36160` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `15216247` <br>( 1.0x ) | `175092` <br>( 0.982 ) | `36160` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `15216247` <br>( 1.0x ) | `175092` <br>( 0.982 ) | `36160` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `15216247` <br>( 1.0x ) | `175092` <br>( 0.982 ) | `36160` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `15216247` <br>( 1.0x ) | `175092` <br>( 0.982 ) | `36160` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `169741639` <br>( 0.3x ) | `193140` <br>( 0.904 ) | `68916` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `169737130` <br>( 0.3x ) | `192992` <br>( 0.903 ) | `68916` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `169737130` <br>( 0.3x ) | `192992` <br>( 0.903 ) | `68916` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `169737130` <br>( 0.3x ) | `192992` <br>( 0.903 ) | `68916` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `169737130` <br>( 0.3x ) | `192992` <br>( 0.903 ) | `68916` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `169737130` <br>( 0.3x ) | `192992` <br>( 0.903 ) | `68916` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `169737130` <br>( 0.3x ) | `192992` <br>( 0.903 ) | `68916` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `54521935` <br>( **Base** ) | `213764` <br>( **Base** ) | `68916` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `72570040` <br>( 0.8x ) | `212960` <br>( 0.996 ) | `68916` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `54639263` <br>( 1.0x ) | `213674` <br>( 1.0 ) | `68916` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `54639263` <br>( 1.0x ) | `213674` <br>( 1.0 ) | `68916` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `54639263` <br>( 1.0x ) | `213674` <br>( 1.0 ) | `68916` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `54639263` <br>( 1.0x ) | `213674` <br>( 1.0 ) | `68916` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `54639263` <br>( 1.0x ) | `213674` <br>( 1.0 ) | `68916` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `54639263` <br>( 1.0x ) | `213674` <br>( 1.0 ) | `68916` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `28539785` <br>( 1.9x ) | `220596` <br>( 1.032 ) | `68916` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `17903709` <br>( 3.0x ) | `220596` <br>( 1.032 ) | `68916` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `13120199` <br>( 4.2x ) | `220596` <br>( 1.032 ) | `68916` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10786471` <br>( 5.1x ) | `220596` <br>( 1.032 ) | `68916` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8757716` <br>( 6.2x ) | `220596` <br>( 1.032 ) | `68916` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8207369` <br>( 6.6x ) | `220596` <br>( 1.032 ) | `68916` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `72692699` <br>( 0.8x ) | `212870` <br>( 0.996 ) | `68916` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `72692699` <br>( 0.8x ) | `212870` <br>( 0.996 ) | `68916` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `72692699` <br>( 0.8x ) | `212870` <br>( 0.996 ) | `68916` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `72692699` <br>( 0.8x ) | `212870` <br>( 0.996 ) | `68916` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `72692699` <br>( 0.8x ) | `212870` <br>( 0.996 ) | `68916` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `72692699` <br>( 0.8x ) | `212870` <br>( 0.996 ) | `68916` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2783581` <br>( 0.6x ) | `337804` <br>( 0.978 ) | `19424` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `2783581` <br>( 0.6x ) | `337846` <br>( 0.978 ) | `19424` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2783581` <br>( 0.6x ) | `337846` <br>( 0.978 ) | `19424` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2783581` <br>( 0.6x ) | `337846` <br>( 0.978 ) | `19424` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2783581` <br>( 0.6x ) | `337846` <br>( 0.978 ) | `19424` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2783581` <br>( 0.6x ) | `337846` <br>( 0.978 ) | `19424` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2783581` <br>( 0.6x ) | `337846` <br>( 0.978 ) | `19424` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1649315` <br>( **Base** ) | `345434` <br>( **Base** ) | `19424` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `2732748` <br>( 0.6x ) | `345436` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `1649279` <br>( 1.0x ) | `345478` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1649279` <br>( 1.0x ) | `345478` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1649279` <br>( 1.0x ) | `345478` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1649279` <br>( 1.0x ) | `345478` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1649279` <br>( 1.0x ) | `345478` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1649279` <br>( 1.0x ) | `345478` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `2049441` <br>( 0.8x ) | `349262` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1768281` <br>( 0.9x ) | `349262` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1627701` <br>( 1.0x ) | `349262` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1558215` <br>( 1.1x ) | `349262` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1552853` <br>( 1.1x ) | `349262` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1551766` <br>( 1.1x ) | `349262` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2732712` <br>( 0.6x ) | `345480` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `2732712` <br>( 0.6x ) | `345480` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `2732712` <br>( 0.6x ) | `345480` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `2732712` <br>( 0.6x ) | `345480` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `2732712` <br>( 0.6x ) | `345480` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `2732712` <br>( 0.6x ) | `345480` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-gcc-o3-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `138790135` <br>( 0.3x ) | `419250` <br>( 0.928 ) | `134448` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `138790170` <br>( 0.3x ) | `419282` <br>( 0.928 ) | `134448` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `138790170` <br>( 0.3x ) | `419282` <br>( 0.928 ) | `134448` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `138790170` <br>( 0.3x ) | `419282` <br>( 0.928 ) | `134448` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `138790170` <br>( 0.3x ) | `419282` <br>( 0.928 ) | `134448` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `138790170` <br>( 0.3x ) | `419282` <br>( 0.928 ) | `134448` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `138790170` <br>( 0.3x ) | `419282` <br>( 0.928 ) | `134448` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `46343084` <br>( **Base** ) | `451948` <br>( **Base** ) | `134464` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `45906828` <br>( 1.0x ) | `448686` <br>( 0.993 ) | `134464` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `46343070` <br>( 1.0x ) | `451996` <br>( 1.0 ) | `134464` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `46343070` <br>( 1.0x ) | `451996` <br>( 1.0 ) | `134464` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `46343070` <br>( 1.0x ) | `451996` <br>( 1.0 ) | `134464` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `46343070` <br>( 1.0x ) | `451996` <br>( 1.0 ) | `134464` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `46343070` <br>( 1.0x ) | `451996` <br>( 1.0 ) | `134464` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `46343070` <br>( 1.0x ) | `451996` <br>( 1.0 ) | `134464` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `23578581` <br>( 2.0x ) | `453584` <br>( 1.004 ) | `134464` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `17459257` <br>( 2.7x ) | `453584` <br>( 1.004 ) | `134464` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `15136515` <br>( 3.1x ) | `453584` <br>( 1.004 ) | `134464` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `14077254` <br>( 3.3x ) | `453584` <br>( 1.004 ) | `134464` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `13992815` <br>( 3.3x ) | `453584` <br>( 1.004 ) | `134464` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `13996204` <br>( 3.3x ) | `453584` <br>( 1.004 ) | `134464` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `45906827` <br>( 1.0x ) | `448734` <br>( 0.993 ) | `134464` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `45906827` <br>( 1.0x ) | `448734` <br>( 0.993 ) | `134464` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `45906827` <br>( 1.0x ) | `448734` <br>( 0.993 ) | `134464` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `45906827` <br>( 1.0x ) | `448734` <br>( 0.993 ) | `134464` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `45906827` <br>( 1.0x ) | `448734` <br>( 0.993 ) | `134464` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `45906827` <br>( 1.0x ) | `448734` <br>( 0.993 ) | `134464` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TFLM-GCC-O3-spike_rv32.csv) to download the raw files for this benchmark.