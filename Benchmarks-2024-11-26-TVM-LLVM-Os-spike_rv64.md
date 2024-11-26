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






## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -Os, Target: spike_rv64 )



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `28356271.0` <br>( 0.6x ) | `104722` <br>( 1.208 ) | `61368` <br>( 2.915 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `24004451.0` <br>( 0.7x ) | `99776` <br>( 1.15 ) | `61288` <br>( 2.911 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `5890709.0` <br>( 2.7x ) | `103714` <br>( 1.196 ) | `61296` <br>( 2.911 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `5796380.0` <br>( 2.7x ) | `103358` <br>( 1.192 ) | `61296` <br>( 2.911 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `5792380.0` <br>( 2.7x ) | `103318` <br>( 1.191 ) | `61296` <br>( 2.911 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `5848725.0` <br>( 2.7x ) | `103574` <br>( 1.194 ) | `61296` <br>( 2.911 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `5847925.0` <br>( 2.7x ) | `103534` <br>( 1.194 ) | `61296` <br>( 2.911 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `5892724.0` <br>( 2.7x ) | `103818` <br>( 1.197 ) | `61296` <br>( 2.911 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `9587040.0` <br>( 1.6x ) | `100828` <br>( 1.163 ) | `61288` <br>( 2.911 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `7929144.0` <br>( 2.0x ) | `100928` <br>( 1.164 ) | `61288` <br>( 2.911 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `7100055.0` <br>( 2.2x ) | `100898` <br>( 1.163 ) | `61288` <br>( 2.911 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `7843373.0` <br>( 2.0x ) | `119332` <br>( 1.376 ) | `61288` <br>( 2.911 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `7854560.0` <br>( 2.0x ) | `119322` <br>( 1.376 ) | `61288` <br>( 2.911 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `7878894.0` <br>( 2.0x ) | `119360` <br>( 1.376 ) | `61288` <br>( 2.911 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `15705418.0` <br>( **Base** ) | `86726` <br>( **Base** ) | `21056` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `15650160.0` <br>( 1.0x ) | `85928` <br>( 0.991 ) | `25520` <br>( 1.212 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `7146391.0` <br>( 2.2x ) | `89814` <br>( 1.036 ) | `21056` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `6265600.0` <br>( 2.5x ) | `89348` <br>( 1.03 ) | `21056` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `5827896.0` <br>( 2.7x ) | `89348` <br>( 1.03 ) | `21056` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `5610909.0` <br>( 2.8x ) | `89348` <br>( 1.03 ) | `21056` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `5610909.0` <br>( 2.8x ) | `89348` <br>( 1.03 ) | `21056` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `5614639.0` <br>( 2.8x ) | `89348` <br>( 1.03 ) | `21056` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `6017576.0` <br>( 2.6x ) | `88016` <br>( 1.015 ) | `25520` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4883519.0` <br>( 3.2x ) | `87590` <br>( 1.01 ) | `25520` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4325223.0` <br>( 3.6x ) | `87590` <br>( 1.01 ) | `25520` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4286092.0` <br>( 3.7x ) | `87590` <br>( 1.01 ) | `25520` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4286092.0` <br>( 3.7x ) | `87590` <br>( 1.01 ) | `25520` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4287957.0` <br>( 3.7x ) | `87590` <br>( 1.01 ) | `25520` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8326965.0` <br>( 1.9x ) | `88586` <br>( 1.021 ) | `25520` <br>( 1.212 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `7451311.0` <br>( 2.1x ) | `88160` <br>( 1.017 ) | `25520` <br>( 1.212 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `7013607.0` <br>( 2.2x ) | `88160` <br>( 1.017 ) | `25520` <br>( 1.212 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `6796620.0` <br>( 2.3x ) | `88160` <br>( 1.017 ) | `25520` <br>( 1.212 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `6796620.0` <br>( 2.3x ) | `88160` <br>( 1.017 ) | `25520` <br>( 1.212 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `6800350.0` <br>( 2.3x ) | `88160` <br>( 1.017 ) | `25520` <br>( 1.212 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `123435843.0` <br>( 0.5x ) | `212766` <br>( 1.585 ) | `110216` <br>( 1.921 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `100169412.0` <br>( 0.6x ) | `205998` <br>( 1.535 ) | `110216` <br>( 1.921 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `24209094.0` <br>( 2.3x ) | `212044` <br>( 1.58 ) | `110216` <br>( 1.921 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24198053.0` <br>( 2.3x ) | `212020` <br>( 1.58 ) | `110216` <br>( 1.921 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24042297.0` <br>( 2.3x ) | `211574` <br>( 1.576 ) | `110216` <br>( 1.921 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24036663.0` <br>( 2.3x ) | `211584` <br>( 1.576 ) | `110216` <br>( 1.921 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24047583.0` <br>( 2.3x ) | `211638` <br>( 1.577 ) | `110216` <br>( 1.921 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24216233.0` <br>( 2.3x ) | `212154` <br>( 1.581 ) | `110216` <br>( 1.921 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `35933045.0` <br>( 1.6x ) | `206850` <br>( 1.541 ) | `110216` <br>( 1.921 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `34755076.0` <br>( 1.6x ) | `207750` <br>( 1.548 ) | `110216` <br>( 1.921 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `34013415.0` <br>( 1.6x ) | `208056` <br>( 1.55 ) | `110216` <br>( 1.921 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `34291886.0` <br>( 1.6x ) | `211168` <br>( 1.573 ) | `110216` <br>( 1.921 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `34303075.0` <br>( 1.6x ) | `211160` <br>( 1.573 ) | `110216` <br>( 1.921 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `34332536.0` <br>( 1.6x ) | `211194` <br>( 1.573 ) | `110216` <br>( 1.921 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `55736927.0` <br>( **Base** ) | `134226` <br>( **Base** ) | `57376` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `71562670.0` <br>( 0.8x ) | `133618` <br>( 0.995 ) | `57376` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `25741863.0` <br>( 2.2x ) | `138106` <br>( 1.029 ) | `57376` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `17778716.0` <br>( 3.1x ) | `137588` <br>( 1.025 ) | `57376` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `14046096.0` <br>( 4.0x ) | `137588` <br>( 1.025 ) | `57376` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `12347539.0` <br>( 4.5x ) | `137588` <br>( 1.025 ) | `57376` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `11519964.0` <br>( 4.8x ) | `137588` <br>( 1.025 ) | `57376` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `10899749.0` <br>( 5.1x ) | `137588` <br>( 1.025 ) | `57376` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15261403.0` <br>( 3.7x ) | `136156` <br>( 1.014 ) | `57376` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `9678205.0` <br>( 5.8x ) | `135638` <br>( 1.011 ) | `57376` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `7132365.0` <br>( 7.8x ) | `135638` <br>( 1.011 ) | `57376` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5890237.0` <br>( 9.5x ) | `135638` <br>( 1.011 ) | `57376` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4963838.0` <br>( 11.2x ) | `135638` <br>( 1.011 ) | `57376` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4716611.0` <br>( 11.8x ) | `135638` <br>( 1.011 ) | `57376` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `19854766.0` <br>( 2.8x ) | `136814` <br>( 1.019 ) | `57376` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `13562787.0` <br>( 4.1x ) | `136296` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `10613527.0` <br>( 5.3x ) | `136296` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `9271834.0` <br>( 6.0x ) | `136296` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `8616474.0` <br>( 6.5x ) | `136296` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `8128684.0` <br>( 6.9x ) | `136296` <br>( 1.015 ) | `57376` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `3202427.0` <br>( 0.5x ) | `578702` <br>( 1.851 ) | `7408` <br>( 1.121 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `3202427.0` <br>( 0.5x ) | `578702` <br>( 1.851 ) | `7408` <br>( 1.121 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `1041694.0` <br>( 1.6x ) | `577898` <br>( 1.848 ) | `7408` <br>( 1.121 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1041457.0` <br>( 1.6x ) | `577774` <br>( 1.848 ) | `7408` <br>( 1.121 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1013976.0` <br>( 1.6x ) | `578660` <br>( 1.85 ) | `7408` <br>( 1.121 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1013976.0` <br>( 1.6x ) | `578660` <br>( 1.85 ) | `7408` <br>( 1.121 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1013976.0` <br>( 1.6x ) | `578660` <br>( 1.85 ) | `7408` <br>( 1.121 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1013976.0` <br>( 1.6x ) | `578660` <br>( 1.85 ) | `7408` <br>( 1.121 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1041694.0` <br>( 1.6x ) | `577898` <br>( 1.848 ) | `7408` <br>( 1.121 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1041457.0` <br>( 1.6x ) | `577774` <br>( 1.848 ) | `7408` <br>( 1.121 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1013976.0` <br>( 1.6x ) | `578660` <br>( 1.85 ) | `7408` <br>( 1.121 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1013976.0` <br>( 1.6x ) | `578660` <br>( 1.85 ) | `7408` <br>( 1.121 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1013976.0` <br>( 1.6x ) | `578660` <br>( 1.85 ) | `7408` <br>( 1.121 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1013976.0` <br>( 1.6x ) | `578660` <br>( 1.85 ) | `7408` <br>( 1.121 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `1662786.0` <br>( **Base** ) | `312718` <br>( **Base** ) | `6608` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `1662787.0` <br>( 1.0x ) | `312720` <br>( 1.0 ) | `6608` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `628443.0` <br>( 2.6x ) | `313474` <br>( 1.002 ) | `6608` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `510980.0` <br>( 3.3x ) | `313058` <br>( 1.001 ) | `6608` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `452260.0` <br>( 3.7x ) | `313058` <br>( 1.001 ) | `6608` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `422901.0` <br>( 3.9x ) | `313060` <br>( 1.001 ) | `6608` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `408219.0` <br>( 4.1x ) | `313056` <br>( 1.001 ) | `6608` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `406381.0` <br>( 4.1x ) | `313066` <br>( 1.001 ) | `6608` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `625472.0` <br>( 2.7x ) | `314186` <br>( 1.005 ) | `6608` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `501954.0` <br>( 3.3x ) | `313772` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `442769.0` <br>( 3.8x ) | `313772` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `413514.0` <br>( 4.0x ) | `313772` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `409831.0` <br>( 4.1x ) | `313778` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `407949.0` <br>( 4.1x ) | `313780` <br>( 1.003 ) | `6608` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `628443.0` <br>( 2.6x ) | `313474` <br>( 1.002 ) | `6608` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `510980.0` <br>( 3.3x ) | `313058` <br>( 1.001 ) | `6608` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `452259.0` <br>( 3.7x ) | `313056` <br>( 1.001 ) | `6608` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `422900.0` <br>( 3.9x ) | `313058` <br>( 1.001 ) | `6608` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `408221.0` <br>( 4.1x ) | `313060` <br>( 1.001 ) | `6608` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `406381.0` <br>( 4.1x ) | `313060` <br>( 1.001 ) | `6608` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241126-tvm-tvmaot-llvm-os-spike_rv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `81866644.0` <br>( 0.5x ) | `536648` <br>( 1.679 ) | `182976` <br>( 2.091 ) | 0 |  NCHW | TVM | Fallback | RV64GC | 0 | - |
| `69686529.0` <br>( 0.6x ) | `519012` <br>( 1.623 ) | `182816` <br>( 2.089 ) | 0 |  NHWC | TVM | Fallback | RV64GC | 0 | - |
| `18255670.0` <br>( 2.4x ) | `532050` <br>( 1.664 ) | `182840` <br>( 2.089 ) | 128 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `18199896.0` <br>( 2.4x ) | `531504` <br>( 1.662 ) | `182840` <br>( 2.089 ) | 256 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `18179623.0` <br>( 2.4x ) | `531288` <br>( 1.662 ) | `182840` <br>( 2.089 ) | 512 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `17986729.0` <br>( 2.5x ) | `530490` <br>( 1.659 ) | `182840` <br>( 2.089 ) | 1024 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `18012143.0` <br>( 2.4x ) | `530716` <br>( 1.66 ) | `182840` <br>( 2.089 ) | 2048 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `18268689.0` <br>( 2.4x ) | `532208` <br>( 1.665 ) | `182840` <br>( 2.089 ) | 4096 |  NCHW | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `28854346.0` <br>( 1.5x ) | `521786` <br>( 1.632 ) | `182816` <br>( 2.089 ) | 128 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `24036439.0` <br>( 1.8x ) | `521668` <br>( 1.632 ) | `182816` <br>( 2.089 ) | 256 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `22239138.0` <br>( 2.0x ) | `522704` <br>( 1.635 ) | `182816` <br>( 2.089 ) | 512 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `22221099.0` <br>( 2.0x ) | `550762` <br>( 1.723 ) | `182816` <br>( 2.089 ) | 1024 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `22424692.0` <br>( 2.0x ) | `578930` <br>( 1.811 ) | `182816` <br>( 2.089 ) | 2048 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `22522523.0` <br>( 2.0x ) | `589050` <br>( 1.842 ) | `182816` <br>( 2.089 ) | 4096 |  NHWC | TVM | Fallback | RV64GCV | 0 | Loop+SLP |
| `44083240.0` <br>( **Base** ) | `319714` <br>( **Base** ) | `87512` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `45097701.0` <br>( 1.0x ) | `319032` <br>( 0.998 ) | `87512` <br>( 1.0 ) | 0 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `18474951.0` <br>( 2.4x ) | `323724` <br>( 1.013 ) | `87512` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15487671.0` <br>( 2.8x ) | `322328` <br>( 1.008 ) | `87512` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `14061513.0` <br>( 3.1x ) | `322336` <br>( 1.008 ) | `87512` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13537305.0` <br>( 3.3x ) | `322332` <br>( 1.008 ) | `87512` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13323558.0` <br>( 3.3x ) | `322332` <br>( 1.008 ) | `87512` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13307090.0` <br>( 3.3x ) | `322336` <br>( 1.008 ) | `87512` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13473675.0` <br>( 3.3x ) | `321952` <br>( 1.007 ) | `87512` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `10152615.0` <br>( 4.3x ) | `320696` <br>( 1.003 ) | `87512` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8861159.0` <br>( 5.0x ) | `320696` <br>( 1.003 ) | `87512` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8359020.0` <br>( 5.3x ) | `320696` <br>( 1.003 ) | `87512` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8311245.0` <br>( 5.3x ) | `320696` <br>( 1.003 ) | `87512` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8313110.0` <br>( 5.3x ) | `320696` <br>( 1.003 ) | `87512` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `22084820.0` <br>( 2.0x ) | `322522` <br>( 1.009 ) | `87512` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `19186160.0` <br>( 2.3x ) | `321266` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17799168.0` <br>( 2.5x ) | `321266` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17274961.0` <br>( 2.6x ) | `321266` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17059348.0` <br>( 2.6x ) | `321262` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17044745.0` <br>( 2.6x ) | `321266` <br>( 1.005 ) | `87512` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TVM-LLVM-Os-spike_rv64.csv) to download the raw files for this benchmark.