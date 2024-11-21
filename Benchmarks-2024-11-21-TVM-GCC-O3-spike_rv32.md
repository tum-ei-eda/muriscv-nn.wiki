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


- TVM : ` Nightly Pre-Build `



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tvm, Backend: tvmaot, Toolchain: gcc, Flags: -O3, Target: spike_rv32 )



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `14159229` <br>( 1.1x ) | `129708` <br>( 1.333 ) | `59468` <br>( 3.093 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `21329955` <br>( 0.8x ) | `102720` <br>( 1.056 ) | `59468` <br>( 3.093 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `14176298` <br>( 1.1x ) | `125792` <br>( 1.293 ) | `59468` <br>( 3.093 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `14176298` <br>( 1.1x ) | `125792` <br>( 1.293 ) | `59468` <br>( 3.093 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `14176298` <br>( 1.1x ) | `125792` <br>( 1.293 ) | `59468` <br>( 3.093 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `14176298` <br>( 1.1x ) | `125792` <br>( 1.293 ) | `59468` <br>( 3.093 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `14176298` <br>( 1.1x ) | `125792` <br>( 1.293 ) | `59468` <br>( 3.093 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `14176298` <br>( 1.1x ) | `125792` <br>( 1.293 ) | `59468` <br>( 3.093 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `21254354` <br>( 0.8x ) | `102860` <br>( 1.057 ) | `59468` <br>( 3.093 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `21254354` <br>( 0.8x ) | `102860` <br>( 1.057 ) | `59468` <br>( 3.093 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `21254354` <br>( 0.8x ) | `102860` <br>( 1.057 ) | `59468` <br>( 3.093 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `21254354` <br>( 0.8x ) | `102860` <br>( 1.057 ) | `59468` <br>( 3.093 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `21254354` <br>( 0.8x ) | `102860` <br>( 1.057 ) | `59468` <br>( 3.093 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `21254354` <br>( 0.8x ) | `102860` <br>( 1.057 ) | `59468` <br>( 3.093 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `16174620` <br>( **Base** ) | `97272` <br>( **Base** ) | `19228` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `15525754` <br>( 1.0x ) | `93888` <br>( 0.965 ) | `23692` <br>( 1.232 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `16174622` <br>( 1.0x ) | `97282` <br>( 1.0 ) | `19228` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16174620` <br>( 1.0x ) | `97274` <br>( 1.0 ) | `19228` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16174623` <br>( 1.0x ) | `97280` <br>( 1.0 ) | `19228` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16174622` <br>( 1.0x ) | `97278` <br>( 1.0 ) | `19228` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16174624` <br>( 1.0x ) | `97284` <br>( 1.0 ) | `19228` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16174623` <br>( 1.0x ) | `97280` <br>( 1.0 ) | `19228` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `8541968` <br>( 1.9x ) | `99414` <br>( 1.022 ) | `23692` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `6582909` <br>( 2.5x ) | `99406` <br>( 1.022 ) | `23692` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5388408` <br>( 3.0x ) | `99412` <br>( 1.022 ) | `23692` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5350816` <br>( 3.0x ) | `99412` <br>( 1.022 ) | `23692` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5354205` <br>( 3.0x ) | `99406` <br>( 1.022 ) | `23692` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5357594` <br>( 3.0x ) | `99410` <br>( 1.022 ) | `23692` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `15525755` <br>( 1.0x ) | `93894` <br>( 0.965 ) | `23692` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `15525755` <br>( 1.0x ) | `93894` <br>( 0.965 ) | `23692` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `15525756` <br>( 1.0x ) | `93900` <br>( 0.965 ) | `23692` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `15525756` <br>( 1.0x ) | `93900` <br>( 0.965 ) | `23692` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `15525756` <br>( 1.0x ) | `93894` <br>( 0.965 ) | `23692` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `15525757` <br>( 1.0x ) | `93902` <br>( 0.965 ) | `23692` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `57355754` <br>( 1.0x ) | `229052` <br>( 1.619 ) | `108380` <br>( 1.952 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `82362772` <br>( 0.7x ) | `210516` <br>( 1.488 ) | `108380` <br>( 1.952 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `57347125` <br>( 1.0x ) | `227504` <br>( 1.608 ) | `108380` <br>( 1.952 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `57347125` <br>( 1.0x ) | `227504` <br>( 1.608 ) | `108380` <br>( 1.952 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `57347125` <br>( 1.0x ) | `227504` <br>( 1.608 ) | `108380` <br>( 1.952 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `57347125` <br>( 1.0x ) | `227504` <br>( 1.608 ) | `108380` <br>( 1.952 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `57347125` <br>( 1.0x ) | `227504` <br>( 1.608 ) | `108380` <br>( 1.952 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `57347125` <br>( 1.0x ) | `227504` <br>( 1.608 ) | `108380` <br>( 1.952 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `82394110` <br>( 0.7x ) | `211220` <br>( 1.493 ) | `108380` <br>( 1.952 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `82394110` <br>( 0.7x ) | `211220` <br>( 1.493 ) | `108380` <br>( 1.952 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `82394110` <br>( 0.7x ) | `211220` <br>( 1.493 ) | `108380` <br>( 1.952 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `82394110` <br>( 0.7x ) | `211220` <br>( 1.493 ) | `108380` <br>( 1.952 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `82394110` <br>( 0.7x ) | `211220` <br>( 1.493 ) | `108380` <br>( 1.952 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `82394110` <br>( 0.7x ) | `211220` <br>( 1.493 ) | `108380` <br>( 1.952 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `54531196` <br>( **Base** ) | `141492` <br>( **Base** ) | `55532` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `72578175` <br>( 0.8x ) | `140640` <br>( 0.994 ) | `55532` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `54649850` <br>( 1.0x ) | `141504` <br>( 1.0 ) | `55532` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `54649848` <br>( 1.0x ) | `141502` <br>( 1.0 ) | `55532` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `54649849` <br>( 1.0x ) | `141502` <br>( 1.0 ) | `55532` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `54649851` <br>( 1.0x ) | `141506` <br>( 1.0 ) | `55532` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `54649850` <br>( 1.0x ) | `141506` <br>( 1.0 ) | `55532` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `54649849` <br>( 1.0x ) | `141502` <br>( 1.0 ) | `55532` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `28551122` <br>( 1.9x ) | `147796` <br>( 1.045 ) | `55532` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `17915045` <br>( 3.0x ) | `147794` <br>( 1.045 ) | `55532` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `13131534` <br>( 4.2x ) | `147788` <br>( 1.044 ) | `55532` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10797807` <br>( 5.1x ) | `147792` <br>( 1.045 ) | `55532` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8769055` <br>( 6.2x ) | `147798` <br>( 1.045 ) | `55532` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8218705` <br>( 6.6x ) | `147792` <br>( 1.045 ) | `55532` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `72696839` <br>( 0.8x ) | `140672` <br>( 0.994 ) | `55532` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `72696834` <br>( 0.8x ) | `140664` <br>( 0.994 ) | `55532` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `72696833` <br>( 0.8x ) | `140660` <br>( 0.994 ) | `55532` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `72696835` <br>( 0.8x ) | `140666` <br>( 0.994 ) | `55532` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `72696832` <br>( 0.8x ) | `140658` <br>( 0.994 ) | `55532` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `72696837` <br>( 0.8x ) | `140670` <br>( 0.994 ) | `55532` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1638224` <br>( 1.0x ) | `585772` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `1638224` <br>( 1.0x ) | `585772` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1638226` <br>( 1.0x ) | `585844` <br>( 1.865 ) | `5556` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1680481` <br>( **Base** ) | `314112` <br>( **Base** ) | `4756` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `1680481` <br>( 1.0x ) | `314112` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `1679534` <br>( 1.0x ) | `314234` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1679534` <br>( 1.0x ) | `314232` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1679534` <br>( 1.0x ) | `314234` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1679534` <br>( 1.0x ) | `314232` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1679534` <br>( 1.0x ) | `314234` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1679534` <br>( 1.0x ) | `314232` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `999137` <br>( 1.7x ) | `316620` <br>( 1.008 ) | `4756` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `717977` <br>( 2.3x ) | `316620` <br>( 1.008 ) | `4756` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `577397` <br>( 2.9x ) | `316620` <br>( 1.008 ) | `4756` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `507911` <br>( 3.3x ) | `316620` <br>( 1.008 ) | `4756` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `502549` <br>( 3.3x ) | `316620` <br>( 1.008 ) | `4756` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `501462` <br>( 3.4x ) | `316620` <br>( 1.008 ) | `4756` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1679534` <br>( 1.0x ) | `314234` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1679534` <br>( 1.0x ) | `314232` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1679534` <br>( 1.0x ) | `314234` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1679534` <br>( 1.0x ) | `314230` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1679534` <br>( 1.0x ) | `314236` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `1679534` <br>( 1.0x ) | `314236` <br>( 1.0 ) | `4756` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tvm-tvmaot-gcc-o3-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `41737089` <br>( 1.1x ) | `598066` <br>( 1.812 ) | `180976` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `60685270` <br>( 0.8x ) | `527742` <br>( 1.599 ) | `180976` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `41660413` <br>( 1.1x ) | `581892` <br>( 1.763 ) | `180976` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `41660413` <br>( 1.1x ) | `581892` <br>( 1.763 ) | `180976` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `41660413` <br>( 1.1x ) | `581892` <br>( 1.763 ) | `180976` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `41660413` <br>( 1.1x ) | `581892` <br>( 1.763 ) | `180976` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `41660413` <br>( 1.1x ) | `581892` <br>( 1.763 ) | `180976` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `41660413` <br>( 1.1x ) | `581892` <br>( 1.763 ) | `180976` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `60372076` <br>( 0.8x ) | `529306` <br>( 1.603 ) | `180976` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `60372076` <br>( 0.8x ) | `529306` <br>( 1.603 ) | `180976` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `60372076` <br>( 0.8x ) | `529306` <br>( 1.603 ) | `180976` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `60372076` <br>( 0.8x ) | `529306` <br>( 1.603 ) | `180976` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `60372076` <br>( 0.8x ) | `529306` <br>( 1.603 ) | `180976` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `60372076` <br>( 0.8x ) | `529306` <br>( 1.603 ) | `180976` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `46442261` <br>( **Base** ) | `330108` <br>( **Base** ) | `85664` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `46011367` <br>( 1.0x ) | `326976` <br>( 0.991 ) | `85664` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `46442263` <br>( 1.0x ) | `330114` <br>( 1.0 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `46442262` <br>( 1.0x ) | `330118` <br>( 1.0 ) | `85664` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `46442265` <br>( 1.0x ) | `330128` <br>( 1.0 ) | `85664` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `46442264` <br>( 1.0x ) | `330120` <br>( 1.0 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `46442257` <br>( 1.0x ) | `330094` <br>( 1.0 ) | `85664` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `46442263` <br>( 1.0x ) | `330110` <br>( 1.0 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `23682892` <br>( 2.0x ) | `332370` <br>( 1.007 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `17563574` <br>( 2.6x ) | `332394` <br>( 1.007 ) | `85664` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `15240829` <br>( 3.0x ) | `332380` <br>( 1.007 ) | `85664` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `14181565` <br>( 3.3x ) | `332368` <br>( 1.007 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `14097128` <br>( 3.3x ) | `332380` <br>( 1.007 ) | `85664` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `14100515` <br>( 3.3x ) | `332368` <br>( 1.007 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `46011370` <br>( 1.0x ) | `326974` <br>( 0.991 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `46011370` <br>( 1.0x ) | `326978` <br>( 0.991 ) | `85664` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `46011369` <br>( 1.0x ) | `326970` <br>( 0.99 ) | `85664` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `46011371` <br>( 1.0x ) | `326976` <br>( 0.991 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `46011368` <br>( 1.0x ) | `326966` <br>( 0.99 ) | `85664` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `46011368` <br>( 1.0x ) | `326970` <br>( 0.99 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TVM-GCC-O3-spike_rv32.csv) to download the raw files for this benchmark.