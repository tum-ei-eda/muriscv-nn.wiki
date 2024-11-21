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






## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -O3, Target: spike_rv32 )



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `38583371` <br>( 0.4x ) | `157028` <br>( 0.891 ) | `36084` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `28760918` <br>( 0.5x ) | `172318` <br>( 0.978 ) | `36092` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `27262138` <br>( 0.6x ) | `172318` <br>( 0.978 ) | `36092` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `26557874` <br>( 0.6x ) | `172318` <br>( 0.978 ) | `36092` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `26209131` <br>( 0.6x ) | `172318` <br>( 0.978 ) | `36092` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `42055875` <br>( 0.4x ) | `172318` <br>( 0.978 ) | `36092` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `42062653` <br>( 0.4x ) | `172318` <br>( 0.978 ) | `36092` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15103274` <br>( **Base** ) | `176242` <br>( **Base** ) | `36084` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `14906717` <br>( 1.0x ) | `176030` <br>( 0.999 ) | `36084` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `5348759` <br>( 2.8x ) | `195010` <br>( 1.106 ) | `36092` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4923020` <br>( 3.1x ) | `195010` <br>( 1.106 ) | `36092` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4605009` <br>( 3.3x ) | `195010` <br>( 1.106 ) | `36092` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5352802` <br>( 2.8x ) | `195010` <br>( 1.106 ) | `36092` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13822118` <br>( 1.1x ) | `195010` <br>( 1.106 ) | `36092` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13825507` <br>( 1.1x ) | `195010` <br>( 1.106 ) | `36092` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4059318` <br>( 3.7x ) | `178620` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2804356` <br>( 5.4x ) | `178620` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2127046` <br>( 7.1x ) | `178620` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2086062` <br>( 7.2x ) | `178620` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2089451` <br>( 7.2x ) | `178620` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2092840` <br>( 7.2x ) | `178620` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `6401195` <br>( 2.4x ) | `195704` <br>( 1.11 ) | `36092` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5731398` <br>( 2.6x ) | `195704` <br>( 1.11 ) | `36092` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5396379` <br>( 2.8x ) | `195704` <br>( 1.11 ) | `36092` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6481028` <br>( 2.3x ) | `195704` <br>( 1.11 ) | `36092` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `14954076` <br>( 1.0x ) | `195704` <br>( 1.11 ) | `36092` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `14960854` <br>( 1.0x ) | `195704` <br>( 1.11 ) | `36092` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `120044787` <br>( 0.5x ) | `197216` <br>( 0.94 ) | `68852` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `52316169` <br>( 1.1x ) | `214280` <br>( 1.022 ) | `68860` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44654741` <br>( 1.3x ) | `214280` <br>( 1.022 ) | `68860` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `82951897` <br>( 0.7x ) | `214280` <br>( 1.022 ) | `68860` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `107868136` <br>( 0.5x ) | `214280` <br>( 1.022 ) | `68860` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `123206876` <br>( 0.5x ) | `214280` <br>( 1.022 ) | `68860` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `123213654` <br>( 0.5x ) | `214280` <br>( 1.022 ) | `68860` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `56211829` <br>( **Base** ) | `209754` <br>( **Base** ) | `68848` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `72238619` <br>( 0.8x ) | `209382` <br>( 0.998 ) | `68848` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `11814783` <br>( 4.8x ) | `231472` <br>( 1.104 ) | `68856` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11335729` <br>( 5.0x ) | `231472` <br>( 1.104 ) | `68856` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14185510` <br>( 4.0x ) | `231472` <br>( 1.104 ) | `68856` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15671021` <br>( 3.6x ) | `231472` <br>( 1.104 ) | `68856` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16348311` <br>( 3.4x ) | `231472` <br>( 1.104 ) | `68856` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `35544301` <br>( 1.6x ) | `231472` <br>( 1.104 ) | `68856` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15148182` <br>( 3.7x ) | `212424` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9564986` <br>( 5.9x ) | `212424` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7019148` <br>( 8.0x ) | `212424` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5777020` <br>( 9.7x ) | `212424` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4852145` <br>( 11.6x ) | `212424` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4606442` <br>( 12.2x ) | `212424` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `17555544` <br>( 3.2x ) | `230938` <br>( 1.101 ) | `68856` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16522777` <br>( 3.4x ) | `230938` <br>( 1.101 ) | `68856` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17283410` <br>( 3.3x ) | `230938` <br>( 1.101 ) | `68856` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16996749` <br>( 3.3x ) | `230938` <br>( 1.101 ) | `68856` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16532317` <br>( 3.4x ) | `230938` <br>( 1.101 ) | `68856` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `43318707` <br>( 1.3x ) | `230938` <br>( 1.101 ) | `68856` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2798517` <br>( 0.6x ) | `342978` <br>( 0.983 ) | `19372` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `794257` <br>( 2.1x ) | `346458` <br>( 0.993 ) | `19372` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `620753` <br>( 2.7x ) | `346458` <br>( 0.993 ) | `19372` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `530289` <br>( 3.2x ) | `346458` <br>( 0.993 ) | `19372` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `485057` <br>( 3.5x ) | `346458` <br>( 0.993 ) | `19372` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `462441` <br>( 3.7x ) | `346458` <br>( 0.993 ) | `19372` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2217849` <br>( 0.8x ) | `346458` <br>( 0.993 ) | `19372` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1688876` <br>( **Base** ) | `348892` <br>( **Base** ) | `19372` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `3038249` <br>( 0.6x ) | `348894` <br>( 1.0 ) | `19372` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `552030` <br>( 3.1x ) | `353948` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `464821` <br>( 3.6x ) | `353948` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `419605` <br>( 4.0x ) | `353948` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `396997` <br>( 4.3x ) | `353948` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `385693` <br>( 4.4x ) | `353948` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1322634` <br>( 1.3x ) | `353948` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1937117` <br>( 0.9x ) | `349998` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1820437` <br>( 0.9x ) | `349998` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1762097` <br>( 1.0x ) | `349998` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1733251` <br>( 1.0x ) | `349998` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1729620` <br>( 1.0x ) | `349998` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1727764` <br>( 1.0x ) | `349998` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `788694` <br>( 2.1x ) | `353950` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `606765` <br>( 2.8x ) | `353950` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `512205` <br>( 3.3x ) | `353950` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `464925` <br>( 3.6x ) | `353950` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `441285` <br>( 3.8x ) | `353950` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `2351722` <br>( 0.7x ) | `353950` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `101700273` <br>( 0.4x ) | `430670` <br>( 0.957 ) | `134388` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `69585191` <br>( 0.6x ) | `445960` <br>( 0.991 ) | `134396` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `67014019` <br>( 0.7x ) | `445960` <br>( 0.991 ) | `134396` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `67133651` <br>( 0.7x ) | `445960` <br>( 0.991 ) | `134396` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `72933816` <br>( 0.6x ) | `445960` <br>( 0.991 ) | `134396` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `79447180` <br>( 0.6x ) | `445960` <br>( 0.991 ) | `134396` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `104950000` <br>( 0.4x ) | `445960` <br>( 0.991 ) | `134396` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45209862` <br>( **Base** ) | `449884` <br>( **Base** ) | `134388` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `44774239` <br>( 1.0x ) | `449672` <br>( 1.0 ) | `134388` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `17456297` <br>( 2.6x ) | `468652` <br>( 1.042 ) | `134396` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17007755` <br>( 2.7x ) | `468652` <br>( 1.042 ) | `134396` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18183880` <br>( 2.5x ) | `468652` <br>( 1.042 ) | `134396` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `21330205` <br>( 2.1x ) | `468652` <br>( 1.042 ) | `134396` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `24856651` <br>( 1.8x ) | `468652` <br>( 1.042 ) | `134396` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `38815794` <br>( 1.2x ) | `468652` <br>( 1.042 ) | `134396` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13248138` <br>( 3.4x ) | `452262` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9927162` <br>( 4.6x ) | `452262` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8635746` <br>( 5.2x ) | `452262` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8131762` <br>( 5.6x ) | `452262` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8087385` <br>( 5.6x ) | `452262` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8090774` <br>( 5.6x ) | `452262` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `20223002` <br>( 2.2x ) | `469346` <br>( 1.043 ) | `134396` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `19937565` <br>( 2.3x ) | `469346` <br>( 1.043 ) | `134396` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `21452282` <br>( 2.1x ) | `469346` <br>( 1.043 ) | `134396` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `24598559` <br>( 1.8x ) | `469346` <br>( 1.043 ) | `134396` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `28124981` <br>( 1.6x ) | `469346` <br>( 1.043 ) | `134396` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `42087501` <br>( 1.1x ) | `469346` <br>( 1.043 ) | `134396` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TFLM-LLVM-O3-spike_rv32.csv) to download the raw files for this benchmark.