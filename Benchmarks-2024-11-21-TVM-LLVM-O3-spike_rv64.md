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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -O3, Target: spike_rv64 )



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `13151076` <br>( 1.2x ) | `123276` <br>( 1.444 ) | `61288` <br>( 2.912 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `20156731` <br>( 0.8x ) | `106608` <br>( 1.249 ) | `61280` <br>( 2.911 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `25188588` <br>( 0.6x ) | `177380` <br>( 2.078 ) | `61280` <br>( 2.911 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `25190699` <br>( 0.6x ) | `177380` <br>( 2.078 ) | `61280` <br>( 2.911 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `25193467` <br>( 0.6x ) | `177380` <br>( 2.078 ) | `61280` <br>( 2.911 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `25199018` <br>( 0.6x ) | `177380` <br>( 2.078 ) | `61280` <br>( 2.911 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `25211658` <br>( 0.6x ) | `177380` <br>( 2.078 ) | `61280` <br>( 2.911 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `25235903` <br>( 0.6x ) | `177380` <br>( 2.078 ) | `61280` <br>( 2.911 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `3633236` <br>( 4.3x ) | `125408` <br>( 1.469 ) | `61280` <br>( 2.911 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `2200422` <br>( 7.1x ) | `125408` <br>( 1.469 ) | `61280` <br>( 2.911 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1484795` <br>( 10.6x ) | `125408` <br>( 1.469 ) | `61280` <br>( 2.911 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1637211` <br>( 9.6x ) | `125408` <br>( 1.469 ) | `61280` <br>( 2.911 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `20562293` <br>( 0.8x ) | `125408` <br>( 1.469 ) | `61280` <br>( 2.911 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `20564158` <br>( 0.8x ) | `125408` <br>( 1.469 ) | `61280` <br>( 2.911 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `15676964` <br>( **Base** ) | `85356` <br>( **Base** ) | `21048` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `15585850` <br>( 1.0x ) | `85248` <br>( 0.999 ) | `25512` <br>( 1.212 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `7078502` <br>( 2.2x ) | `93966` <br>( 1.101 ) | `21048` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `6492170` <br>( 2.4x ) | `93966` <br>( 1.101 ) | `21048` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `6202043` <br>( 2.5x ) | `93966` <br>( 1.101 ) | `21048` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `6057912` <br>( 2.6x ) | `93966` <br>( 1.101 ) | `21048` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `14530525` <br>( 1.1x ) | `93966` <br>( 1.101 ) | `21048` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `14532390` <br>( 1.1x ) | `93966` <br>( 1.101 ) | `21048` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `6000272` <br>( 2.6x ) | `87942` <br>( 1.03 ) | `25512` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4866264` <br>( 3.2x ) | `87942` <br>( 1.03 ) | `25512` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4307992` <br>( 3.6x ) | `87942` <br>( 1.03 ) | `25512` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4268873` <br>( 3.7x ) | `87942` <br>( 1.03 ) | `25512` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4268873` <br>( 3.7x ) | `87942` <br>( 1.03 ) | `25512` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4270738` <br>( 3.7x ) | `87942` <br>( 1.03 ) | `25512` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8198450` <br>( 1.9x ) | `94596` <br>( 1.108 ) | `25512` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `7612118` <br>( 2.1x ) | `94596` <br>( 1.108 ) | `25512` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `7321991` <br>( 2.1x ) | `94596` <br>( 1.108 ) | `25512` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `7177860` <br>( 2.2x ) | `94596` <br>( 1.108 ) | `25512` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15650473` <br>( 1.0x ) | `94596` <br>( 1.108 ) | `25512` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15654203` <br>( 1.0x ) | `94596` <br>( 1.108 ) | `25512` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `58410657` <br>( 1.0x ) | `224164` <br>( 1.689 ) | `110208` <br>( 1.921 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `67859808` <br>( 0.8x ) | `221728` <br>( 1.671 ) | `110208` <br>( 1.921 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `110153895` <br>( 0.5x ) | `291112` <br>( 2.194 ) | `110208` <br>( 1.921 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `110118149` <br>( 0.5x ) | `291108` <br>( 2.194 ) | `110208` <br>( 1.921 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `110327550` <br>( 0.5x ) | `291108` <br>( 2.194 ) | `110208` <br>( 1.921 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `110333107` <br>( 0.5x ) | `291112` <br>( 2.194 ) | `110208` <br>( 1.921 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `110341764` <br>( 0.5x ) | `291112` <br>( 2.194 ) | `110208` <br>( 1.921 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `110360412` <br>( 0.5x ) | `291108` <br>( 2.194 ) | `110208` <br>( 1.921 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `33941538` <br>( 1.6x ) | `219572` <br>( 1.655 ) | `110208` <br>( 1.921 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `30816398` <br>( 1.8x ) | `219558` <br>( 1.654 ) | `110208` <br>( 1.921 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `29337411` <br>( 1.9x ) | `219560` <br>( 1.654 ) | `110208` <br>( 1.921 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `53821895` <br>( 1.0x ) | `219572` <br>( 1.655 ) | `110208` <br>( 1.921 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `70125313` <br>( 0.8x ) | `219558` <br>( 1.654 ) | `110208` <br>( 1.921 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `70127178` <br>( 0.8x ) | `219558` <br>( 1.654 ) | `110208` <br>( 1.921 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `55595602` <br>( **Base** ) | `132708` <br>( **Base** ) | `57368` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `71339536` <br>( 0.8x ) | `132376` <br>( 0.997 ) | `57368` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `13519312` <br>( 4.1x ) | `142208` <br>( 1.072 ) | `57368` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `11083068` <br>( 5.0x ) | `142208` <br>( 1.072 ) | `57368` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13889346` <br>( 4.0x ) | `142208` <br>( 1.072 ) | `57368` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15369489` <br>( 3.6x ) | `142208` <br>( 1.072 ) | `57368` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `16042061` <br>( 3.5x ) | `142208` <br>( 1.072 ) | `57368` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `35236028` <br>( 1.6x ) | `142208` <br>( 1.072 ) | `57368` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15156941` <br>( 3.7x ) | `135434` <br>( 1.021 ) | `57368` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `9573741` <br>( 5.8x ) | `135434` <br>( 1.021 ) | `57368` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `7027901` <br>( 7.9x ) | `135434` <br>( 1.021 ) | `57368` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5785773` <br>( 9.6x ) | `135434` <br>( 1.021 ) | `57368` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4859374` <br>( 11.4x ) | `135434` <br>( 1.021 ) | `57368` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4612147` <br>( 12.1x ) | `135434` <br>( 1.021 ) | `57368` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `16882943` <br>( 3.3x ) | `141530` <br>( 1.066 ) | `57368` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15848275` <br>( 3.5x ) | `141530` <br>( 1.066 ) | `57368` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16600784` <br>( 3.3x ) | `141530` <br>( 1.066 ) | `57368` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16309299` <br>( 3.4x ) | `141530` <br>( 1.066 ) | `57368` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15837039` <br>( 3.5x ) | `141530` <br>( 1.066 ) | `57368` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `42621406` <br>( 1.3x ) | `141530` <br>( 1.066 ) | `57368` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1628946` <br>( 1.0x ) | `580582` <br>( 1.87 ) | `7400` <br>( 1.121 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `1628946` <br>( 1.0x ) | `580582` <br>( 1.87 ) | `7400` <br>( 1.121 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `821720` <br>( 2.0x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `763231` <br>( 2.2x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `742171` <br>( 2.2x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `729642` <br>( 2.3x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `722445` <br>( 2.3x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `862318` <br>( 1.9x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `821720` <br>( 2.0x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `763231` <br>( 2.2x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `742171` <br>( 2.2x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `729642` <br>( 2.3x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `722445` <br>( 2.3x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `862318` <br>( 1.9x ) | `583906` <br>( 1.881 ) | `7400` <br>( 1.121 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1663942` <br>( **Base** ) | `310454` <br>( **Base** ) | `6600` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `1663942` <br>( 1.0x ) | `310454` <br>( 1.0 ) | `6600` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `577144` <br>( 2.9x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `491116` <br>( 3.4x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `445900` <br>( 3.7x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `423292` <br>( 3.9x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `411988` <br>( 4.0x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1350517` <br>( 1.2x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `618047` <br>( 2.7x ) | `311876` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `499679` <br>( 3.3x ) | `311876` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `440495` <br>( 3.8x ) | `311876` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `411239` <br>( 4.0x ) | `311876` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `407555` <br>( 4.1x ) | `311876` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `405671` <br>( 4.1x ) | `311876` <br>( 1.005 ) | `6600` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `577144` <br>( 2.9x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `491116` <br>( 3.4x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `445900` <br>( 3.7x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `423292` <br>( 3.9x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `411988` <br>( 4.0x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `1350517` <br>( 1.2x ) | `311718` <br>( 1.004 ) | `6600` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-llvm-o3-spike_rv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `37388763` <br>( 1.2x ) | `572690` <br>( 1.799 ) | `182872` <br>( 2.09 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `53420041` <br>( 0.8x ) | `548724` <br>( 1.724 ) | `182816` <br>( 2.089 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `67859943` <br>( 0.6x ) | `710370` <br>( 2.232 ) | `182824` <br>( 2.089 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `67815248` <br>( 0.6x ) | `710370` <br>( 2.232 ) | `182824` <br>( 2.089 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `67817113` <br>( 0.6x ) | `710370` <br>( 2.232 ) | `182824` <br>( 2.089 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `67822708` <br>( 0.6x ) | `710370` <br>( 2.232 ) | `182824` <br>( 2.089 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `67833897` <br>( 0.6x ) | `710368` <br>( 2.232 ) | `182824` <br>( 2.089 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `67856280` <br>( 0.6x ) | `710374` <br>( 2.232 ) | `182824` <br>( 2.089 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `11903426` <br>( 3.7x ) | `620378` <br>( 1.949 ) | `182816` <br>( 2.089 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `8466268` <br>( 5.2x ) | `620380` <br>( 1.949 ) | `182816` <br>( 2.089 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `9189144` <br>( 4.8x ) | `620372` <br>( 1.949 ) | `182816` <br>( 2.089 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `17558774` <br>( 2.5x ) | `620372` <br>( 1.949 ) | `182816` <br>( 2.089 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `25851857` <br>( 1.7x ) | `620380` <br>( 1.949 ) | `182816` <br>( 2.089 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `50337939` <br>( 0.9x ) | `620378` <br>( 1.949 ) | `182816` <br>( 2.089 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `43962962` <br>( **Base** ) | `318326` <br>( **Base** ) | `87504` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `44776163` <br>( 1.0x ) | `318352` <br>( 1.0 ) | `87504` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `16957252` <br>( 2.6x ) | `327884` <br>( 1.03 ) | `87504` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `16536868` <br>( 2.7x ) | `327886` <br>( 1.03 ) | `87504` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `17695660` <br>( 2.5x ) | `327886` <br>( 1.03 ) | `87504` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `20847469` <br>( 2.1x ) | `327886` <br>( 1.03 ) | `87504` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `24372650` <br>( 1.8x ) | `327886` <br>( 1.03 ) | `87504` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `38337437` <br>( 1.1x ) | `327884` <br>( 1.03 ) | `87504` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13369553` <br>( 3.3x ) | `321874` <br>( 1.011 ) | `87504` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `10048568` <br>( 4.4x ) | `321872` <br>( 1.011 ) | `87504` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8757149` <br>( 5.0x ) | `321876` <br>( 1.011 ) | `87504` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8255028` <br>( 5.3x ) | `321874` <br>( 1.011 ) | `87504` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8207262` <br>( 5.4x ) | `321876` <br>( 1.011 ) | `87504` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8209127` <br>( 5.4x ) | `321876` <br>( 1.011 ) | `87504` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `20504097` <br>( 2.1x ) | `328556` <br>( 1.032 ) | `87504` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `20226561` <br>( 2.2x ) | `328556` <br>( 1.032 ) | `87504` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `21744490` <br>( 2.0x ) | `328556` <br>( 1.032 ) | `87504` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `24896299` <br>( 1.8x ) | `328556` <br>( 1.032 ) | `87504` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `28421479` <br>( 1.5x ) | `328552` <br>( 1.032 ) | `87504` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `42388131` <br>( 1.0x ) | `328552` <br>( 1.032 ) | `87504` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-LLVM-O3-spike_rv64.csv) to download the raw files for this benchmark.