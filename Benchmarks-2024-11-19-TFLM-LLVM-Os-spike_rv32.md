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






## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -Os, Target: spike_rv32 )



<a name="20241119-tflm-tflmi-llvm-os-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `39294217` <br>( 0.4x ) | `146784` <br>( 0.86 ) | `36060` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `33486320` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31693648` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30797312` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30349144` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352533` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352533` <br>( 0.5x ) | `152822` <br>( 0.895 ) | `36068` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15086527` <br>( **Base** ) | `170734` <br>( **Base** ) | `36060` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `14946565` <br>( 1.0x ) | `169880` <br>( 0.995 ) | `36060` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `6142945` <br>( 2.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5140254` <br>( 2.9x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4639006` <br>( 3.3x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351675` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351675` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4355064` <br>( 3.5x ) | `181802` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4077937` <br>( 3.7x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2822959` <br>( 5.3x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2145641` <br>( 7.0x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2104653` <br>( 7.2x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2108042` <br>( 7.2x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2111431` <br>( 7.1x ) | `171946` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `6890043` <br>( 2.2x ) | `180626` <br>( 1.058 ) | `36068` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5922632` <br>( 2.5x ) | `180626` <br>( 1.058 ) | `36068` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5439024` <br>( 2.8x ) | `180626` <br>( 1.058 ) | `36068` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5169441` <br>( 2.9x ) | `180626` <br>( 1.058 ) | `36068` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5169441` <br>( 2.9x ) | `180626` <br>( 1.058 ) | `36068` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5172830` <br>( 2.9x ) | `180626` <br>( 1.058 ) | `36068` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241119-tflm-tflmi-llvm-os-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `121052840` <br>( 0.5x ) | `188506` <br>( 0.921 ) | `68828` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `56885482` <br>( 1.0x ) | `194494` <br>( 0.951 ) | `68836` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `47128826` <br>( 1.2x ) | `194494` <br>( 0.951 ) | `68836` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44781922` <br>( 1.3x ) | `194494` <br>( 0.951 ) | `68836` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44348118` <br>( 1.3x ) | `194494` <br>( 0.951 ) | `68836` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44351507` <br>( 1.3x ) | `194494` <br>( 0.951 ) | `68836` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44351507` <br>( 1.3x ) | `194494` <br>( 0.951 ) | `68836` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `56361734` <br>( **Base** ) | `204622` <br>( **Base** ) | `68824` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `72373035` <br>( 0.8x ) | `203976` <br>( 0.997 ) | `68824` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `26153796` <br>( 2.2x ) | `215920` <br>( 1.055 ) | `68832` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18289009` <br>( 3.1x ) | `215920` <br>( 1.055 ) | `68832` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14602473` <br>( 3.9x ) | `215920` <br>( 1.055 ) | `68832` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12926434` <br>( 4.4x ) | `215920` <br>( 1.055 ) | `68832` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12107234` <br>( 4.7x ) | `215920` <br>( 1.055 ) | `68832` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11496223` <br>( 4.9x ) | `215920` <br>( 1.055 ) | `68832` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15252556` <br>( 3.7x ) | `206548` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9669360` <br>( 5.8x ) | `206548` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7123522` <br>( 7.9x ) | `206548` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5881394` <br>( 9.6x ) | `206548` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4956519` <br>( 11.4x ) | `206548` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4710816` <br>( 12.0x ) | `206548` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `20413187` <br>( 2.8x ) | `214644` <br>( 1.049 ) | `68832` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `14317512` <br>( 3.9x ) | `214644` <br>( 1.049 ) | `68832` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `11460236` <br>( 4.9x ) | `214644` <br>( 1.049 ) | `68832` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `10161963` <br>( 5.5x ) | `214644` <br>( 1.049 ) | `68832` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `9527083` <br>( 5.9x ) | `214644` <br>( 1.049 ) | `68832` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `9054312` <br>( 6.2x ) | `214644` <br>( 1.049 ) | `68832` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241119-tflm-tflmi-llvm-os-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2797025` <br>( 0.6x ) | `342072` <br>( 0.983 ) | `19364` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `898484` <br>( 1.9x ) | `344098` <br>( 0.989 ) | `19364` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `668212` <br>( 2.5x ) | `344098` <br>( 0.989 ) | `19364` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `553076` <br>( 3.0x ) | `344098` <br>( 0.989 ) | `19364` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `495508` <br>( 3.4x ) | `344098` <br>( 0.989 ) | `19364` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `466724` <br>( 3.6x ) | `344098` <br>( 0.989 ) | `19364` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `466529` <br>( 3.6x ) | `344098` <br>( 0.989 ) | `19364` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1683764` <br>( **Base** ) | `347942` <br>( **Base** ) | `19364` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `3036470` <br>( 0.6x ) | `347944` <br>( 1.0 ) | `19364` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `594867` <br>( 2.8x ) | `352042` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `480947` <br>( 3.5x ) | `352042` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `423987` <br>( 4.0x ) | `352042` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `395507` <br>( 4.3x ) | `352042` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `381267` <br>( 4.4x ) | `352042` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `379483` <br>( 4.4x ) | `352042` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1940438` <br>( 0.9x ) | `349462` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1823758` <br>( 0.9x ) | `349462` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1765418` <br>( 1.0x ) | `349462` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1736572` <br>( 1.0x ) | `349462` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1732941` <br>( 1.0x ) | `349462` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1731085` <br>( 1.0x ) | `349462` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `928878` <br>( 1.8x ) | `352044` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `666926` <br>( 2.5x ) | `352044` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `535950` <br>( 3.1x ) | `352044` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `470462` <br>( 3.6x ) | `352044` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `437718` <br>( 3.8x ) | `352044` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `433630` <br>( 3.9x ) | `352044` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241119-tflm-tflmi-llvm-os-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `103593216` <br>( 0.4x ) | `420426` <br>( 0.946 ) | `134364` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `72363231` <br>( 0.6x ) | `426464` <br>( 0.96 ) | `134372` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `67201823` <br>( 0.7x ) | `426464` <br>( 0.96 ) | `134372` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `64750143` <br>( 0.7x ) | `426464` <br>( 0.96 ) | `134372` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63717839` <br>( 0.7x ) | `426464` <br>( 0.96 ) | `134372` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63301844` <br>( 0.7x ) | `426464` <br>( 0.96 ) | `134372` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63269560` <br>( 0.7x ) | `426464` <br>( 0.96 ) | `134372` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45186114` <br>( **Base** ) | `444376` <br>( **Base** ) | `134364` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `44936981` <br>( 1.0x ) | `443522` <br>( 0.998 ) | `134364` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `19572597` <br>( 2.3x ) | `455444` <br>( 1.025 ) | `134372` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16706197` <br>( 2.7x ) | `455444` <br>( 1.025 ) | `134372` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15333013` <br>( 2.9x ) | `455444` <br>( 1.025 ) | `134372` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14832162` <br>( 3.0x ) | `455444` <br>( 1.025 ) | `134372` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14625642` <br>( 3.1x ) | `455444` <br>( 1.025 ) | `134372` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14611595` <br>( 3.1x ) | `455444` <br>( 1.025 ) | `134372` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13372108` <br>( 3.4x ) | `445588` <br>( 1.003 ) | `134364` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10051108` <br>( 4.5x ) | `445588` <br>( 1.003 ) | `134364` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8759680` <br>( 5.2x ) | `445588` <br>( 1.003 ) | `134364` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8255690` <br>( 5.5x ) | `445588` <br>( 1.003 ) | `134364` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8211310` <br>( 5.5x ) | `445588` <br>( 1.003 ) | `134364` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8214699` <br>( 5.5x ) | `445588` <br>( 1.003 ) | `134364` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `22412675` <br>( 2.0x ) | `454268` <br>( 1.022 ) | `134372` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `19628931` <br>( 2.3x ) | `454268` <br>( 1.022 ) | `134372` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `18297075` <br>( 2.5x ) | `454268` <br>( 1.022 ) | `134372` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17796152` <br>( 2.5x ) | `454268` <br>( 1.022 ) | `134372` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17589596` <br>( 2.6x ) | `454268` <br>( 1.022 ) | `134372` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17575531` <br>( 2.6x ) | `454268` <br>( 1.022 ) | `134372` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-19-TFLM-LLVM-Os-spike_rv32.csv) to download the raw files for this benchmark.