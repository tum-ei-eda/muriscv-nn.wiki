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


- TVM : ` Nightly Pre-Build `



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os, Target: spike_rv32 )



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `29352385.0` <br>( 0.5x ) | `112074` <br>( 1.208 ) | `59444` <br>( 3.094 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `24905657.0` <br>( 0.6x ) | `105418` <br>( 1.136 ) | `59444` <br>( 3.094 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `6062412.0` <br>( 2.5x ) | `108746` <br>( 1.172 ) | `59444` <br>( 3.094 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `5953622.0` <br>( 2.5x ) | `108430` <br>( 1.168 ) | `59444` <br>( 3.094 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `5950021.0` <br>( 2.6x ) | `108382` <br>( 1.168 ) | `59444` <br>( 3.094 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `5998841.0` <br>( 2.5x ) | `108514` <br>( 1.169 ) | `59444` <br>( 3.094 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `5998041.0` <br>( 2.5x ) | `108472` <br>( 1.169 ) | `59444` <br>( 3.094 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `6062500.0` <br>( 2.5x ) | `108806` <br>( 1.172 ) | `59444` <br>( 3.094 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10045091.0` <br>( 1.5x ) | `105956` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `8397190.0` <br>( 1.8x ) | `106016` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7578215.0` <br>( 2.0x ) | `105982` <br>( 1.142 ) | `59444` <br>( 3.094 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7608739.0` <br>( 2.0x ) | `114746` <br>( 1.236 ) | `59444` <br>( 3.094 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7618909.0` <br>( 2.0x ) | `114736` <br>( 1.236 ) | `59444` <br>( 3.094 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7642767.0` <br>( 2.0x ) | `114770` <br>( 1.237 ) | `59444` <br>( 3.094 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `15175868.0` <br>( **Base** ) | `92800` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `14592937.0` <br>( 1.0x ) | `91906` <br>( 0.99 ) | `23676` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `7274038.0` <br>( 2.1x ) | `95848` <br>( 1.033 ) | `19284` <br>( 1.004 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6431759.0` <br>( 2.4x ) | `95916` <br>( 1.034 ) | `19212` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6010703.0` <br>( 2.5x ) | `95916` <br>( 1.034 ) | `19212` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5800175.0` <br>( 2.6x ) | `95916` <br>( 1.034 ) | `19212` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5803566.0` <br>( 2.6x ) | `95916` <br>( 1.034 ) | `19212` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5806957.0` <br>( 2.6x ) | `95916` <br>( 1.034 ) | `19212` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5126075.0` <br>( 3.0x ) | `93856` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3997232.0` <br>( 3.8x ) | `93830` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3438954.0` <br>( 4.4x ) | `93830` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3397966.0` <br>( 4.5x ) | `93830` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3401357.0` <br>( 4.5x ) | `93830` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3404748.0` <br>( 4.5x ) | `93830` <br>( 1.011 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8112710.0` <br>( 1.9x ) | `94632` <br>( 1.02 ) | `23748` <br>( 1.236 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6968615.0` <br>( 2.2x ) | `94660` <br>( 1.02 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6547559.0` <br>( 2.3x ) | `94660` <br>( 1.02 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6337031.0` <br>( 2.4x ) | `94660` <br>( 1.02 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6340422.0` <br>( 2.4x ) | `94660` <br>( 1.02 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6343813.0` <br>( 2.4x ) | `94660` <br>( 1.02 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `124501936.0` <br>( 0.5x ) | `221284` <br>( 1.578 ) | `108356` <br>( 1.952 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `101622289.0` <br>( 0.6x ) | `211726` <br>( 1.509 ) | `108356` <br>( 1.952 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `25170952.0` <br>( 2.2x ) | `217408` <br>( 1.55 ) | `108356` <br>( 1.952 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25155888.0` <br>( 2.2x ) | `217348` <br>( 1.55 ) | `108356` <br>( 1.952 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25019744.0` <br>( 2.3x ) | `216940` <br>( 1.547 ) | `108356` <br>( 1.952 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25022616.0` <br>( 2.3x ) | `216942` <br>( 1.547 ) | `108356` <br>( 1.952 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25034376.0` <br>( 2.3x ) | `217018` <br>( 1.547 ) | `108356` <br>( 1.952 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25171042.0` <br>( 2.2x ) | `217480` <br>( 1.551 ) | `108356` <br>( 1.952 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `37232958.0` <br>( 1.5x ) | `212500` <br>( 1.515 ) | `108356` <br>( 1.952 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `29613469.0` <br>( 1.9x ) | `212748` <br>( 1.517 ) | `108356` <br>( 1.952 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `28405908.0` <br>( 2.0x ) | `212998` <br>( 1.519 ) | `108356` <br>( 1.952 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `28177354.0` <br>( 2.0x ) | `214364` <br>( 1.528 ) | `108356` <br>( 1.952 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `28187524.0` <br>( 2.0x ) | `214352` <br>( 1.528 ) | `108356` <br>( 1.952 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `28211384.0` <br>( 2.0x ) | `214394` <br>( 1.529 ) | `108356` <br>( 1.952 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `56369537.0` <br>( **Base** ) | `140264` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `72416104.0` <br>( 0.8x ) | `139562` <br>( 0.995 ) | `55516` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `26154394.0` <br>( 2.2x ) | `143788` <br>( 1.025 ) | `55588` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18289639.0` <br>( 3.1x ) | `143986` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14603103.0` <br>( 3.9x ) | `143986` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12923675.0` <br>( 4.4x ) | `143986` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12107866.0` <br>( 4.7x ) | `143986` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11496857.0` <br>( 4.9x ) | `143986` <br>( 1.027 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15258029.0` <br>( 3.7x ) | `142010` <br>( 1.012 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9674870.0` <br>( 5.8x ) | `142138` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7129032.0` <br>( 7.9x ) | `142138` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5886904.0` <br>( 9.6x ) | `142138` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4962031.0` <br>( 11.4x ) | `142138` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4716330.0` <br>( 12.0x ) | `142138` <br>( 1.013 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `20453340.0` <br>( 2.8x ) | `142456` <br>( 1.016 ) | `55588` <br>( 1.001 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `14358057.0` <br>( 3.9x ) | `142654` <br>( 1.017 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `11500961.0` <br>( 4.9x ) | `142654` <br>( 1.017 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `10199389.0` <br>( 5.5x ) | `142654` <br>( 1.017 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `9567900.0` <br>( 5.9x ) | `142654` <br>( 1.017 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `9095131.0` <br>( 6.2x ) | `142654` <br>( 1.017 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3199919.0` <br>( 0.5x ) | `583712` <br>( 1.837 ) | `5548` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `3199919.0` <br>( 0.5x ) | `583712` <br>( 1.837 ) | `5548` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `1043749.0` <br>( 1.6x ) | `582890` <br>( 1.834 ) | `5548` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1043512.0` <br>( 1.6x ) | `582730` <br>( 1.834 ) | `5548` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1011667.0` <br>( 1.7x ) | `583598` <br>( 1.837 ) | `5548` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1011667.0` <br>( 1.7x ) | `583598` <br>( 1.837 ) | `5548` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1011667.0` <br>( 1.7x ) | `583598` <br>( 1.837 ) | `5548` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1011667.0` <br>( 1.7x ) | `583598` <br>( 1.837 ) | `5548` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1043749.0` <br>( 1.6x ) | `582890` <br>( 1.834 ) | `5548` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1043512.0` <br>( 1.6x ) | `582730` <br>( 1.834 ) | `5548` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1011667.0` <br>( 1.7x ) | `583598` <br>( 1.837 ) | `5548` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1011667.0` <br>( 1.7x ) | `583598` <br>( 1.837 ) | `5548` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1011667.0` <br>( 1.7x ) | `583598` <br>( 1.837 ) | `5548` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1011667.0` <br>( 1.7x ) | `583598` <br>( 1.837 ) | `5548` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1719800.0` <br>( **Base** ) | `317776` <br>( **Base** ) | `4748` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `1719799.0` <br>( 1.0x ) | `317774` <br>( 1.0 ) | `4748` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `629246.0` <br>( 2.7x ) | `318386` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `515327.0` <br>( 3.3x ) | `318392` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `458368.0` <br>( 3.8x ) | `318394` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `429887.0` <br>( 4.0x ) | `318392` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `415648.0` <br>( 4.1x ) | `318394` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `413863.0` <br>( 4.2x ) | `318392` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `618596.0` <br>( 2.8x ) | `319154` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `501916.0` <br>( 3.4x ) | `319156` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `443576.0` <br>( 3.9x ) | `319156` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `414731.0` <br>( 4.1x ) | `319162` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `411100.0` <br>( 4.2x ) | `319166` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `409242.0` <br>( 4.2x ) | `319156` <br>( 1.004 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `629245.0` <br>( 2.7x ) | `318384` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `515327.0` <br>( 3.3x ) | `318392` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `458367.0` <br>( 3.8x ) | `318392` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `429888.0` <br>( 4.0x ) | `318394` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `415648.0` <br>( 4.1x ) | `318394` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `413862.0` <br>( 4.2x ) | `318388` <br>( 1.002 ) | `4748` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `84665066.0` <br>( 0.5x ) | `547952` <br>( 1.683 ) | `180952` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `72595771.0` <br>( 0.6x ) | `525892` <br>( 1.615 ) | `180952` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `18324281.0` <br>( 2.5x ) | `537750` <br>( 1.652 ) | `180952` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18256876.0` <br>( 2.5x ) | `537196` <br>( 1.65 ) | `180952` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18229025.0` <br>( 2.5x ) | `537036` <br>( 1.649 ) | `180952` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `17943620.0` <br>( 2.5x ) | `536246` <br>( 1.647 ) | `180952` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `17983142.0` <br>( 2.5x ) | `536428` <br>( 1.648 ) | `180952` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `18345322.0` <br>( 2.5x ) | `537898` <br>( 1.652 ) | `180952` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `30922641.0` <br>( 1.5x ) | `527206` <br>( 1.619 ) | `180952` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `26038427.0` <br>( 1.7x ) | `527038` <br>( 1.619 ) | `180952` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `24005335.0` <br>( 1.9x ) | `527548` <br>( 1.62 ) | `180952` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `23462157.0` <br>( 1.9x ) | `539900` <br>( 1.658 ) | `180952` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `23450001.0` <br>( 1.9x ) | `558972` <br>( 1.717 ) | `180952` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `23566926.0` <br>( 1.9x ) | `566904` <br>( 1.741 ) | `180952` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `45298332.0` <br>( **Base** ) | `325598` <br>( **Base** ) | `85648` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `45106025.0` <br>( 1.0x ) | `324836` <br>( 0.998 ) | `85648` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `19674527.0` <br>( 2.3x ) | `329680` <br>( 1.013 ) | `85864` <br>( 1.003 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16808164.0` <br>( 2.7x ) | `329924` <br>( 1.013 ) | `85648` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15434981.0` <br>( 2.9x ) | `329928` <br>( 1.013 ) | `85648` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14930740.0` <br>( 3.0x ) | `329924` <br>( 1.013 ) | `85648` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14727610.0` <br>( 3.1x ) | `329918` <br>( 1.013 ) | `85648` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14713567.0` <br>( 3.1x ) | `329928` <br>( 1.013 ) | `85648` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13476527.0` <br>( 3.4x ) | `327760` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10155571.0` <br>( 4.5x ) | `327924` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8864143.0` <br>( 5.1x ) | `327926` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8360153.0` <br>( 5.4x ) | `327924` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8315775.0` <br>( 5.4x ) | `327924` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8319166.0` <br>( 5.4x ) | `327926` <br>( 1.007 ) | `85648` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `22583692.0` <br>( 2.0x ) | `328586` <br>( 1.009 ) | `85864` <br>( 1.003 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `18959143.0` <br>( 2.4x ) | `328792` <br>( 1.01 ) | `85648` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17627431.0` <br>( 2.6x ) | `328792` <br>( 1.01 ) | `85648` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17123191.0` <br>( 2.6x ) | `328790` <br>( 1.01 ) | `85648` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16920062.0` <br>( 2.7x ) | `328792` <br>( 1.01 ) | `85648` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16906017.0` <br>( 2.7x ) | `328792` <br>( 1.01 ) | `85648` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TVM-LLVM-Os-spike_rv32.csv) to download the raw files for this benchmark.