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


- TVM : ` Nightly Pre-Build `



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os, Target: spike_rv64 )



<a name="20241118-tvm-tvmaot-llvm-os-spike_rv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `28356244` <br>( 0.6x ) | `102320` <br>( 1.214 ) | `61360` <br>( 2.915 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `24009555` <br>( 0.7x ) | `97374` <br>( 1.155 ) | `61280` <br>( 2.911 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `5890684` <br>( 2.7x ) | `101312` <br>( 1.202 ) | `61288` <br>( 2.912 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `5890684` <br>( 2.7x ) | `101312` <br>( 1.202 ) | `61288` <br>( 2.912 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `5890684` <br>( 2.7x ) | `101312` <br>( 1.202 ) | `61288` <br>( 2.912 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `5890684` <br>( 2.7x ) | `101312` <br>( 1.202 ) | `61288` <br>( 2.912 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `5890684` <br>( 2.7x ) | `101312` <br>( 1.202 ) | `61288` <br>( 2.912 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `5892549` <br>( 2.7x ) | `101312` <br>( 1.202 ) | `61288` <br>( 2.912 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `9587015` <br>( 1.6x ) | `98426` <br>( 1.167 ) | `61280` <br>( 2.911 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `7929015` <br>( 2.0x ) | `98426` <br>( 1.167 ) | `61280` <br>( 2.911 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `7100015` <br>( 2.2x ) | `98426` <br>( 1.167 ) | `61280` <br>( 2.911 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `6685515` <br>( 2.3x ) | `98426` <br>( 1.167 ) | `61280` <br>( 2.911 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `6685515` <br>( 2.3x ) | `98426` <br>( 1.167 ) | `61280` <br>( 2.911 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `6685515` <br>( 2.3x ) | `98426` <br>( 1.167 ) | `61280` <br>( 2.911 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `15705400` <br>( **Base** ) | `84318` <br>( **Base** ) | `21048` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `7141242` <br>( 2.2x ) | `87406` <br>( 1.037 ) | `21048` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `6265589` <br>( 2.5x ) | `87406` <br>( 1.037 ) | `21048` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `5827885` <br>( 2.7x ) | `87406` <br>( 1.037 ) | `21048` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `5610898` <br>( 2.8x ) | `87406` <br>( 1.037 ) | `21048` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `5610898` <br>( 2.8x ) | `87406` <br>( 1.037 ) | `21048` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `5614628` <br>( 2.8x ) | `87406` <br>( 1.037 ) | `21048` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `6022685` <br>( 2.6x ) | `85608` <br>( 1.015 ) | `25512` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4888629` <br>( 3.2x ) | `85608` <br>( 1.015 ) | `25512` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4330333` <br>( 3.6x ) | `85608` <br>( 1.015 ) | `25512` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4291202` <br>( 3.7x ) | `85608` <br>( 1.015 ) | `25512` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4291202` <br>( 3.7x ) | `85608` <br>( 1.015 ) | `25512` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4293067` <br>( 3.7x ) | `85608` <br>( 1.015 ) | `25512` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |



<a name="20241118-tvm-tvmaot-llvm-os-spike_rv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `123430647` <br>( 0.5x ) | `210362` <br>( 1.596 ) | `110208` <br>( 1.921 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `100169350` <br>( 0.6x ) | `203596` <br>( 1.545 ) | `110208` <br>( 1.921 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `24209026` <br>( 2.3x ) | `209638` <br>( 1.59 ) | `110208` <br>( 1.921 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24209026` <br>( 2.3x ) | `209638` <br>( 1.59 ) | `110208` <br>( 1.921 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24209027` <br>( 2.3x ) | `209640` <br>( 1.59 ) | `110208` <br>( 1.921 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24209027` <br>( 2.3x ) | `209640` <br>( 1.59 ) | `110208` <br>( 1.921 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24209028` <br>( 2.3x ) | `209642` <br>( 1.59 ) | `110208` <br>( 1.921 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24210893` <br>( 2.3x ) | `209642` <br>( 1.59 ) | `110208` <br>( 1.921 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `35938112` <br>( 1.6x ) | `204460` <br>( 1.551 ) | `110208` <br>( 1.921 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `26886718` <br>( 2.1x ) | `204448` <br>( 1.551 ) | `110208` <br>( 1.921 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24622016` <br>( 2.3x ) | `204460` <br>( 1.551 ) | `110208` <br>( 1.921 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24177792` <br>( 2.3x ) | `204460` <br>( 1.551 ) | `110208` <br>( 1.921 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24177790` <br>( 2.3x ) | `204448` <br>( 1.551 ) | `110208` <br>( 1.921 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24177790` <br>( 2.3x ) | `204448` <br>( 1.551 ) | `110208` <br>( 1.921 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `55742014` <br>( **Base** ) | `131818` <br>( **Base** ) | `57368` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `25746948` <br>( 2.2x ) | `135698` <br>( 1.029 ) | `57368` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `17783799` <br>( 3.1x ) | `135698` <br>( 1.029 ) | `57368` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `14051179` <br>( 4.0x ) | `135698` <br>( 1.029 ) | `57368` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `12352622` <br>( 4.5x ) | `135698` <br>( 1.029 ) | `57368` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `11525047` <br>( 4.8x ) | `135698` <br>( 1.029 ) | `57368` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `10904832` <br>( 5.1x ) | `135698` <br>( 1.029 ) | `57368` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15256232` <br>( 3.7x ) | `133748` <br>( 1.015 ) | `57368` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `9673032` <br>( 5.8x ) | `133748` <br>( 1.015 ) | `57368` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `7127192` <br>( 7.8x ) | `133748` <br>( 1.015 ) | `57368` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5885064` <br>( 9.5x ) | `133748` <br>( 1.015 ) | `57368` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4958665` <br>( 11.2x ) | `133748` <br>( 1.015 ) | `57368` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4711438` <br>( 11.8x ) | `133748` <br>( 1.015 ) | `57368` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |



<a name="20241118-tvm-tvmaot-llvm-os-spike_rv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3197040` <br>( 0.5x ) | `576294` <br>( 1.857 ) | `7400` <br>( 1.121 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `3197040` <br>( 0.5x ) | `576294` <br>( 1.857 ) | `7400` <br>( 1.121 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1036307` <br>( 1.6x ) | `575490` <br>( 1.855 ) | `7400` <br>( 1.121 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1667784` <br>( **Base** ) | `310308` <br>( **Base** ) | `6600` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `628314` <br>( 2.7x ) | `311064` <br>( 1.002 ) | `6600` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `510873` <br>( 3.3x ) | `311062` <br>( 1.002 ) | `6600` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `452153` <br>( 3.7x ) | `311062` <br>( 1.002 ) | `6600` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `422794` <br>( 3.9x ) | `311068` <br>( 1.002 ) | `6600` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `408112` <br>( 4.1x ) | `311060` <br>( 1.002 ) | `6600` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `406273` <br>( 4.1x ) | `311062` <br>( 1.002 ) | `6600` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `620215` <br>( 2.7x ) | `311778` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `501847` <br>( 3.3x ) | `311778` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `442662` <br>( 3.8x ) | `311776` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `413407` <br>( 4.0x ) | `311778` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `409721` <br>( 4.1x ) | `311774` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `407839` <br>( 4.1x ) | `311778` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |



<a name="20241118-tvm-tvmaot-llvm-os-spike_rv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `81861282` <br>( 0.5x ) | `534248` <br>( 1.684 ) | `182968` <br>( 2.091 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `69691432` <br>( 0.6x ) | `516610` <br>( 1.628 ) | `182808` <br>( 2.089 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `18260567` <br>( 2.4x ) | `529648` <br>( 1.669 ) | `182832` <br>( 2.089 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `18260564` <br>( 2.4x ) | `529644` <br>( 1.669 ) | `182832` <br>( 2.089 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `18260565` <br>( 2.4x ) | `529644` <br>( 1.669 ) | `182832` <br>( 2.089 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `18260567` <br>( 2.4x ) | `529648` <br>( 1.669 ) | `182832` <br>( 2.089 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `18260564` <br>( 2.4x ) | `529642` <br>( 1.669 ) | `182832` <br>( 2.089 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `18262431` <br>( 2.4x ) | `529646` <br>( 1.669 ) | `182832` <br>( 2.089 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `28854119` <br>( 1.5x ) | `519382` <br>( 1.637 ) | `182808` <br>( 2.089 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24202200` <br>( 1.8x ) | `519384` <br>( 1.637 ) | `182808` <br>( 2.089 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `21996047` <br>( 2.0x ) | `519384` <br>( 1.637 ) | `182808` <br>( 2.089 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `21070381` <br>( 2.1x ) | `519384` <br>( 1.637 ) | `182808` <br>( 2.089 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `20704332` <br>( 2.1x ) | `519384` <br>( 1.637 ) | `182808` <br>( 2.089 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `20678261` <br>( 2.1x ) | `519384` <br>( 1.637 ) | `182808` <br>( 2.089 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `44077978` <br>( **Base** ) | `317302` <br>( **Base** ) | `87504` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `18469688` <br>( 2.4x ) | `321316` <br>( 1.013 ) | `87504` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15492695` <br>( 2.8x ) | `321314` <br>( 1.013 ) | `87504` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `14066535` <br>( 3.1x ) | `321314` <br>( 1.013 ) | `87504` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13542327` <br>( 3.3x ) | `321310` <br>( 1.013 ) | `87504` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13328581` <br>( 3.3x ) | `321314` <br>( 1.013 ) | `87504` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13312112` <br>( 3.3x ) | `321312` <br>( 1.013 ) | `87504` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13478670` <br>( 3.3x ) | `319544` <br>( 1.007 ) | `87504` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `10157613` <br>( 4.3x ) | `319540` <br>( 1.007 ) | `87504` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8866158` <br>( 5.0x ) | `319544` <br>( 1.007 ) | `87504` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8364019` <br>( 5.3x ) | `319544` <br>( 1.007 ) | `87504` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8316244` <br>( 5.3x ) | `319544` <br>( 1.007 ) | `87504` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8318109` <br>( 5.3x ) | `319544` <br>( 1.007 ) | `87504` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |








## Original data

Click [here](Benchmarks-2024-11-18-TVM-LLVM-Os-spike_rv64.csv) to download the raw files for this benchmark.