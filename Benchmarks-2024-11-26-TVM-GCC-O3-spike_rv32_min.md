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



### Models


- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

- TODO: others!

### Frameworks

- MLonMCU : `develop`


- TVM : ` Nightly Pre-Build `



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -O3, Target: spike_rv32_min )



<a name="20241126-tvm-tvmaot-gcc-o3-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `13876919.0` <br>( 1.2x ) | `173272` <br>( 1.282 ) | `59524` <br>( 3.098 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `21391826.0` <br>( 0.7x ) | `139356` <br>( 1.031 ) | `59524` <br>( 3.098 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `193648` <br>( 1.432 ) | `59524` <br>( 3.098 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `198256` <br>( 1.467 ) | `59540` <br>( 3.099 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `188972` <br>( 1.398 ) | `59524` <br>( 3.098 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `186088` <br>( 1.377 ) | `59524` <br>( 3.098 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `184564` <br>( 1.365 ) | `59524` <br>( 3.098 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `185012` <br>( 1.369 ) | `59524` <br>( 3.098 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `8592663.0` <br>( 1.9x ) | `150036` <br>( 1.11 ) | `59524` <br>( 3.098 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `5611376.0` <br>( 2.8x ) | `156220` <br>( 1.156 ) | `59524` <br>( 3.098 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `4083144.0` <br>( 3.9x ) | `148644` <br>( 1.1 ) | `59524` <br>( 3.098 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `145796` <br>( 1.079 ) | `59524` <br>( 3.098 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `141788` <br>( 1.049 ) | `59524` <br>( 3.098 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `142252` <br>( 1.052 ) | `59524` <br>( 3.098 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15992123.0` <br>( **Base** ) | `135184` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `15567347.0` <br>( 1.0x ) | `131876` <br>( 0.976 ) | `23676` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `154184` <br>( 1.141 ) | `19220` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `149920` <br>( 1.109 ) | `19220` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `150856` <br>( 1.116 ) | `19220` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `152284` <br>( 1.126 ) | `19220` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `154976` <br>( 1.146 ) | `19220` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `158808` <br>( 1.175 ) | `19220` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `9232699.0` <br>( 1.7x ) | `139392` <br>( 1.031 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `6955335.0` <br>( 2.3x ) | `139384` <br>( 1.031 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5720449.0` <br>( 2.8x ) | `139376` <br>( 1.031 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5683005.0` <br>( 2.8x ) | `139392` <br>( 1.031 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5682908.0` <br>( 2.8x ) | `139384` <br>( 1.031 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `5683604.0` <br>( 2.8x ) | `139376` <br>( 1.031 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `151232` <br>( 1.119 ) | `23684` <br>( 1.233 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `146900` <br>( 1.087 ) | `23684` <br>( 1.233 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `147832` <br>( 1.094 ) | `23684` <br>( 1.233 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `149240` <br>( 1.104 ) | `23684` <br>( 1.233 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `151964` <br>( 1.124 ) | `23684` <br>( 1.233 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `155812` <br>( 1.153 ) | `23684` <br>( 1.233 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-gcc-o3-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `57186170.0` <br>( 1.0x ) | `272732` <br>( 1.539 ) | `108436` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `77338123.0` <br>( 0.7x ) | `247408` <br>( 1.396 ) | `108436` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `31657864.0` <br>( 1.7x ) | `283772` <br>( 1.602 ) | `108436` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `282024` <br>( 1.592 ) | `108452` <br>( 1.954 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `279592` <br>( 1.578 ) | `108436` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `274460` <br>( 1.549 ) | `108436` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `271388` <br>( 1.532 ) | `108436` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `271836` <br>( 1.534 ) | `108436` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `48394399.0` <br>( 1.1x ) | `250132` <br>( 1.412 ) | `108436` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `24624932.0` <br>( 2.2x ) | `252348` <br>( 1.424 ) | `108436` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `17769825.0` <br>( 3.1x ) | `254620` <br>( 1.437 ) | `108436` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `31519082.0` <br>( 1.7x ) | `252040` <br>( 1.423 ) | `108436` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `50378763.0` <br>( 1.1x ) | `249956` <br>( 1.411 ) | `108436` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `75069483.0` <br>( 0.7x ) | `248788` <br>( 1.404 ) | `108436` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54574146.0` <br>( **Base** ) | `177172` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72411794.0` <br>( 0.8x ) | `176348` <br>( 0.995 ) | `55516` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `196772` <br>( 1.111 ) | `55524` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `191832` <br>( 1.083 ) | `55524` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `192548` <br>( 1.087 ) | `55524` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `192584` <br>( 1.087 ) | `55524` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `192548` <br>( 1.087 ) | `55524` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `192548` <br>( 1.087 ) | `55524` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `32262857.0` <br>( 1.7x ) | `186340` <br>( 1.052 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `19851039.0` <br>( 2.7x ) | `186336` <br>( 1.052 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `14223209.0` <br>( 3.8x ) | `186328` <br>( 1.052 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `11477999.0` <br>( 4.8x ) | `186388` <br>( 1.052 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `9291034.0` <br>( 5.9x ) | `186384` <br>( 1.052 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `8701584.0` <br>( 6.3x ) | `186396` <br>( 1.052 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `195868` <br>( 1.106 ) | `55524` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `190956` <br>( 1.078 ) | `55524` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `191684` <br>( 1.082 ) | `55524` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `191704` <br>( 1.082 ) | `55524` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `191676` <br>( 1.082 ) | `55524` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `191672` <br>( 1.082 ) | `55524` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-gcc-o3-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1644138.0` <br>( 1.0x ) | `616908` <br>( 1.789 ) | `5548` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `1644138.0` <br>( 1.0x ) | `616908` <br>( 1.789 ) | `5548` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `629216` <br>( 1.825 ) | `5548` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `792130.0` <br>( 2.1x ) | `625752` <br>( 1.815 ) | `5548` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `743869.0` <br>( 2.3x ) | `622244` <br>( 1.805 ) | `5548` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `660420` <br>( 1.916 ) | `5548` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `629404` <br>( 1.826 ) | `5548` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `765436.0` <br>( 2.2x ) | `633180` <br>( 1.836 ) | `5548` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `629216` <br>( 1.825 ) | `5548` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `792130.0` <br>( 2.1x ) | `625752` <br>( 1.815 ) | `5548` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `743869.0` <br>( 2.3x ) | `622244` <br>( 1.805 ) | `5548` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `660420` <br>( 1.916 ) | `5548` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `629404` <br>( 1.826 ) | `5548` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `765436.0` <br>( 2.2x ) | `633180` <br>( 1.836 ) | `5548` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1681370.0` <br>( **Base** ) | `344776` <br>( **Base** ) | `4748` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `1681366.0` <br>( 1.0x ) | `344760` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `345604` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `345616` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `345692` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `345608` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `345596` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `345580` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `942562.0` <br>( 1.8x ) | `348264` <br>( 1.01 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `696338.0` <br>( 2.4x ) | `348244` <br>( 1.01 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `573232.0` <br>( 2.9x ) | `348260` <br>( 1.01 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `512309.0` <br>( 3.3x ) | `348244` <br>( 1.01 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `505075.0` <br>( 3.3x ) | `348256` <br>( 1.01 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `501486.0` <br>( 3.4x ) | `348236` <br>( 1.01 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `345604` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `345604` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `345696` <br>( 1.003 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `345612` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `345592` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `345588` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-gcc-o3-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `41269432.0` <br>( 1.1x ) | `656992` <br>( 1.775 ) | `181032` <br>( 2.114 ) | 0 |  NCHW | TVM | Fallback | RV32IM | 0 | - |
| `59286676.0` <br>( 0.8x ) | `568408` <br>( 1.536 ) | `181032` <br>( 2.114 ) | 0 |  NHWC | TVM | Fallback | RV32IM | 0 | - |
| `-` <br>( ?x ) | `709180` <br>( 1.916 ) | `181032` <br>( 2.114 ) | 128 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `712244` <br>( 1.925 ) | `181048` <br>( 2.114 ) | 256 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `686204` <br>( 1.854 ) | `181032` <br>( 2.114 ) | 512 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `673064` <br>( 1.819 ) | `181032` <br>( 2.114 ) | 1024 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `643616` <br>( 1.739 ) | `181032` <br>( 2.114 ) | 2048 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `643448` <br>( 1.739 ) | `181032` <br>( 2.114 ) | 4096 |  NCHW | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `27907921.0` <br>( 1.6x ) | `594676` <br>( 1.607 ) | `181032` <br>( 2.114 ) | 128 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `20335461.0` <br>( 2.2x ) | `608156` <br>( 1.643 ) | `181032` <br>( 2.114 ) | 256 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `625420` <br>( 1.69 ) | `181032` <br>( 2.114 ) | 512 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `605128` <br>( 1.635 ) | `181032` <br>( 2.114 ) | 1024 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `591116` <br>( 1.597 ) | `181032` <br>( 2.114 ) | 2048 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `592852` <br>( 1.602 ) | `181032` <br>( 2.114 ) | 4096 |  NHWC | TVM | Fallback | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45375770.0` <br>( **Base** ) | `370092` <br>( **Base** ) | `85648` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `45719918.0` <br>( 1.0x ) | `367012` <br>( 0.992 ) | `85648` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `389704` <br>( 1.053 ) | `85656` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `385276` <br>( 1.041 ) | `85656` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `386208` <br>( 1.044 ) | `85656` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `387652` <br>( 1.047 ) | `85656` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `390352` <br>( 1.055 ) | `85656` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `394172` <br>( 1.065 ) | `85656` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `374516` <br>( 1.012 ) | `85648` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `374528` <br>( 1.012 ) | `85648` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `374524` <br>( 1.012 ) | `85648` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `374524` <br>( 1.012 ) | `85648` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `374532` <br>( 1.012 ) | `85648` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `374524` <br>( 1.012 ) | `85648` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `386912` <br>( 1.045 ) | `85656` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `382508` <br>( 1.034 ) | `85656` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `383396` <br>( 1.036 ) | `85656` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `384824` <br>( 1.04 ) | `85656` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `387524` <br>( 1.047 ) | `85656` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `391368` <br>( 1.057 ) | `85656` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TVM-GCC-O3-spike_rv32_min.csv) to download the raw files for this benchmark.