## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)


### Toolchains



- LLVM/Clang:
  - TODO: Version
  - Linker: lld (TODO)
  - RISC-V GCC for Headers, libc,...


### Models


- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

- TODO: others!

### Package Versions

- MLonMCU : main


- TVM :  Nightly Pre-Build 


- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes





## Results (Framework: tvm, Backend: tvmaot, Toolchain: llvm, Flags: -O3)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `13664442` <br>( 1.1x ) | `128044` <br>( 1.392 ) | `59508` <br>( 3.097 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `23395474` <br>( 0.7x ) | `112466` <br>( 1.222 ) | `59508` <br>( 3.097 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `12283411` <br>( 1.3x ) | `109692` <br>( 1.192 ) | `51336` <br>( 2.672 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 0 | - |
| `23395187` <br>( 0.7x ) | `112510` <br>( 1.223 ) | `59508` <br>( 3.097 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 0 | - |
| `7139459` <br>( 2.2x ) | `128154` <br>( 1.393 ) | `59508` <br>( 3.097 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7139616` <br>( 2.2x ) | `128154` <br>( 1.393 ) | `59508` <br>( 3.097 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7143883` <br>( 2.2x ) | `128154` <br>( 1.393 ) | `59508` <br>( 3.097 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7147202` <br>( 2.2x ) | `128154` <br>( 1.393 ) | `59508` <br>( 3.097 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7155530` <br>( 2.2x ) | `128154` <br>( 1.393 ) | `59508` <br>( 3.097 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `7172475` <br>( 2.2x ) | `128154` <br>( 1.393 ) | `59508` <br>( 3.097 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `3675716` <br>( 4.3x ) | `134828` <br>( 1.465 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `2239792` <br>( 7.0x ) | `134828` <br>( 1.465 ) | `59508` <br>( 3.097 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1522890` <br>( 10.3x ) | `134828` <br>( 1.465 ) | `59508` <br>( 3.097 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1758669` <br>( 8.9x ) | `134828` <br>( 1.465 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `22748654` <br>( 0.7x ) | `134828` <br>( 1.465 ) | `59508` <br>( 3.097 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `22755432` <br>( 0.7x ) | `134828` <br>( 1.465 ) | `59508` <br>( 3.097 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `4770885` <br>( 3.3x ) | `113932` <br>( 1.238 ) | `51336` <br>( 2.672 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `3818945` <br>( 4.1x ) | `113932` <br>( 1.238 ) | `51336` <br>( 2.672 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `3471225` <br>( 4.5x ) | `113932` <br>( 1.238 ) | `51336` <br>( 2.672 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `3484756` <br>( 4.5x ) | `113932` <br>( 1.238 ) | `51336` <br>( 2.672 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `11401697` <br>( 1.4x ) | `113932` <br>( 1.238 ) | `51336` <br>( 2.672 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `11405086` <br>( 1.4x ) | `113932` <br>( 1.238 ) | `51336` <br>( 2.672 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `3675556` <br>( 4.3x ) | `135082` <br>( 1.468 ) | `59508` <br>( 3.097 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `2239696` <br>( 7.0x ) | `135082` <br>( 1.468 ) | `59508` <br>( 3.097 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1522826` <br>( 10.3x ) | `135082` <br>( 1.468 ) | `59508` <br>( 3.097 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1758621` <br>( 8.9x ) | `135082` <br>( 1.468 ) | `59508` <br>( 3.097 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `22749585` <br>( 0.7x ) | `135082` <br>( 1.468 ) | `59508` <br>( 3.097 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `22756363` <br>( 0.7x ) | `135082` <br>( 1.468 ) | `59508` <br>( 3.097 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `15686016` <br>( **Base** ) | `92018` <br>( **Base** ) | `19212` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `5932120` <br>( 2.6x ) | `99776` <br>( 1.084 ) | `19212` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5317611` <br>( 2.9x ) | `99776` <br>( 1.084 ) | `19212` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5013136` <br>( 3.1x ) | `99776` <br>( 1.084 ) | `19212` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4859204` <br>( 3.2x ) | `99776` <br>( 1.084 ) | `19212` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13842025` <br>( 1.1x ) | `99776` <br>( 1.084 ) | `19212` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13845414` <br>( 1.1x ) | `99776` <br>( 1.084 ) | `19212` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5171345` <br>( 3.0x ) | `93796` <br>( 1.019 ) | `23676` <br>( 1.232 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4031599` <br>( 3.9x ) | `93796` <br>( 1.019 ) | `23676` <br>( 1.232 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3470329` <br>( 4.5x ) | `93796` <br>( 1.019 ) | `23676` <br>( 1.232 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3427845` <br>( 4.6x ) | `93796` <br>( 1.019 ) | `23676` <br>( 1.232 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3431234` <br>( 4.6x ) | `93796` <br>( 1.019 ) | `23676` <br>( 1.232 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3434623` <br>( 4.6x ) | `93796` <br>( 1.019 ) | `23676` <br>( 1.232 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `61246491` <br>( 1.0x ) | `233312` <br>( 1.675 ) | `108420` <br>( 1.953 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `82672618` <br>( 0.7x ) | `215978` <br>( 1.551 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `52034838` <br>( 1.1x ) | `224980` <br>( 1.615 ) | `92236` <br>( 1.661 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 0 | - |
| `82672333` <br>( 0.7x ) | `215980` <br>( 1.551 ) | `108420` <br>( 1.953 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 0 | - |
| `67927841` <br>( 0.9x ) | `277116` <br>( 1.989 ) | `108420` <br>( 1.953 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `67890198` <br>( 0.9x ) | `277120` <br>( 1.989 ) | `108420` <br>( 1.953 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `68445549` <br>( 0.9x ) | `277116` <br>( 1.989 ) | `108420` <br>( 1.953 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `68452279` <br>( 0.9x ) | `277120` <br>( 1.989 ) | `108420` <br>( 1.953 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `68470537` <br>( 0.9x ) | `277116` <br>( 1.989 ) | `108420` <br>( 1.953 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `68501040` <br>( 0.9x ) | `277120` <br>( 1.989 ) | `108420` <br>( 1.953 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `28923316` <br>( 2.0x ) | `225874` <br>( 1.622 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `25786661` <br>( 2.3x ) | `225874` <br>( 1.622 ) | `108420` <br>( 1.953 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `24262821` <br>( 2.4x ) | `225878` <br>( 1.622 ) | `108420` <br>( 1.953 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `53047914` <br>( 1.1x ) | `225874` <br>( 1.622 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `72079578` <br>( 0.8x ) | `225874` <br>( 1.622 ) | `108420` <br>( 1.953 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `72079578` <br>( 0.8x ) | `225878` <br>( 1.622 ) | `108420` <br>( 1.953 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `16656626` <br>( 3.5x ) | `253106` <br>( 1.817 ) | `92236` <br>( 1.661 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `12991896` <br>( 4.5x ) | `253108` <br>( 1.817 ) | `92236` <br>( 1.661 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `29398137` <br>( 2.0x ) | `253100` <br>( 1.817 ) | `92236` <br>( 1.661 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `42815949` <br>( 1.4x ) | `253108` <br>( 1.817 ) | `92236` <br>( 1.661 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `55172121` <br>( 1.1x ) | `253100` <br>( 1.817 ) | `92236` <br>( 1.661 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `55212789` <br>( 1.1x ) | `253100` <br>( 1.817 ) | `92236` <br>( 1.661 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `28923320` <br>( 2.0x ) | `225824` <br>( 1.621 ) | `108420` <br>( 1.953 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `25786681` <br>( 2.3x ) | `225828` <br>( 1.621 ) | `108420` <br>( 1.953 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `24262849` <br>( 2.4x ) | `225828` <br>( 1.621 ) | `108420` <br>( 1.953 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `53047946` <br>( 1.1x ) | `225828` <br>( 1.621 ) | `108420` <br>( 1.953 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `72080454` <br>( 0.8x ) | `225824` <br>( 1.621 ) | `108420` <br>( 1.953 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `72080454` <br>( 0.8x ) | `225828` <br>( 1.621 ) | `108420` <br>( 1.953 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `58326869` <br>( **Base** ) | `139294` <br>( **Base** ) | `55516` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `11900749` <br>( 4.9x ) | `148314` <br>( 1.065 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11560823` <br>( 5.0x ) | `148314` <br>( 1.065 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14587109` <br>( 4.0x ) | `148314` <br>( 1.065 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16152643` <br>( 3.6x ) | `148314` <br>( 1.065 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16856344` <br>( 3.5x ) | `148314` <br>( 1.065 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `36746643` <br>( 1.6x ) | `148314` <br>( 1.065 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15306726` <br>( 3.8x ) | `141274` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9721738` <br>( 6.0x ) | `141274` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7175004` <br>( 8.1x ) | `141274` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5932428` <br>( 9.8x ) | `141274` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5007329` <br>( 11.6x ) | `141274` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4761514` <br>( 12.2x ) | `141274` <br>( 1.014 ) | `55516` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `1669213` <br>( 1.0x ) | `586676` <br>( 1.856 ) | `5572` <br>( 1.168 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `1669213` <br>( 1.0x ) | `586676` <br>( 1.856 ) | `5572` <br>( 1.168 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `2246254` <br>( 0.8x ) | `609586` <br>( 1.929 ) | `6884` <br>( 1.443 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 0 | - |
| `2246254` <br>( 0.8x ) | `609586` <br>( 1.929 ) | `6884` <br>( 1.443 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 0 | - |
| `758695` <br>( 2.3x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `757749` <br>( 2.3x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `767299` <br>( 2.2x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `767299` <br>( 2.2x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `767299` <br>( 2.2x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `767299` <br>( 2.2x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `758695` <br>( 2.3x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `757749` <br>( 2.3x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `767299` <br>( 2.2x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `767299` <br>( 2.2x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `767299` <br>( 2.2x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `767299` <br>( 2.2x ) | `588236` <br>( 1.861 ) | `5572` <br>( 1.168 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `1181651` <br>( 1.5x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1141790` <br>( 1.5x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1123466` <br>( 1.5x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1116913` <br>( 1.5x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1115331` <br>( 1.5x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1428115` <br>( 1.2x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1181651` <br>( 1.5x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1141790` <br>( 1.5x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1123466` <br>( 1.5x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1116913` <br>( 1.5x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1115331` <br>( 1.5x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1428115` <br>( 1.2x ) | `603170` <br>( 1.909 ) | `6884` <br>( 1.443 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `1721506` <br>( **Base** ) | `316028` <br>( **Base** ) | `4772` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `574417` <br>( 3.0x ) | `317392` <br>( 1.004 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `488812` <br>( 3.5x ) | `317392` <br>( 1.004 ) | `4772` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `443596` <br>( 3.9x ) | `317392` <br>( 1.004 ) | `4772` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `420988` <br>( 4.1x ) | `317392` <br>( 1.004 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `409684` <br>( 4.2x ) | `317392` <br>( 1.004 ) | `4772` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1391992` <br>( 1.2x ) | `317392` <br>( 1.004 ) | `4772` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `615192` <br>( 2.8x ) | `316630` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `498512` <br>( 3.5x ) | `316630` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `440172` <br>( 3.9x ) | `316630` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `411326` <br>( 4.2x ) | `316630` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `407695` <br>( 4.2x ) | `316630` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `405839` <br>( 4.2x ) | `316630` <br>( 1.002 ) | `4772` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Layout |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  ------ |  --------- | ---- | ---- | ---- | -------------------|
| `41879031` <br>( 1.1x ) | `597138` <br>( 1.839 ) | `181040` <br>( 2.113 ) | 0 |  NCHW | TVM | Fallback | RV32GC | 0 | - |
| `65386575` <br>( 0.7x ) | `555062` <br>( 1.71 ) | `181040` <br>( 2.113 ) | 0 |  NHWC | TVM | Fallback | RV32GC | 0 | - |
| `37578987` <br>( 1.3x ) | `548584` <br>( 1.69 ) | `181040` <br>( 2.113 ) | 0 |  NCHW | TVM | Autotuned | RV32GC | 0 | - |
| `65386579` <br>( 0.7x ) | `555066` <br>( 1.71 ) | `181040` <br>( 2.113 ) | 0 |  NHWC | TVM | Autotuned | RV32GC | 0 | - |
| `52933559` <br>( 0.9x ) | `707430` <br>( 2.179 ) | `181040` <br>( 2.113 ) | 128 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `52870805` <br>( 0.9x ) | `707430` <br>( 2.179 ) | `181040` <br>( 2.113 ) | 256 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `52874192` <br>( 0.9x ) | `707428` <br>( 2.179 ) | `181040` <br>( 2.113 ) | 512 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `52884358` <br>( 0.9x ) | `707426` <br>( 2.179 ) | `181040` <br>( 2.113 ) | 1024 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `52908083` <br>( 0.9x ) | `707430` <br>( 2.179 ) | `181040` <br>( 2.113 ) | 2048 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `52952139` <br>( 0.9x ) | `707428` <br>( 2.179 ) | `181040` <br>( 2.113 ) | 4096 |  NCHW | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `12994108` <br>( 3.6x ) | `643496` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 128 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `9328731` <br>( 5.0x ) | `643494` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 256 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `10058015` <br>( 4.7x ) | `643496` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 512 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `19247154` <br>( 2.4x ) | `643494` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 1024 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `29273026` <br>( 1.6x ) | `643496` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 2048 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `57503730` <br>( 0.8x ) | `643490` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 4096 |  NHWC | TVM | Fallback | RV32GCV | 0 | Loop+SLP |
| `16977626` <br>( 2.8x ) | `577216` <br>( 1.778 ) | `181040` <br>( 2.113 ) | 128 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `14937576` <br>( 3.1x ) | `577218` <br>( 1.778 ) | `181040` <br>( 2.113 ) | 256 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `15798673` <br>( 3.0x ) | `577222` <br>( 1.778 ) | `181040` <br>( 2.113 ) | 512 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `18682102` <br>( 2.5x ) | `577222` <br>( 1.778 ) | `181040` <br>( 2.113 ) | 1024 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `22882259` <br>( 2.1x ) | `577210` <br>( 1.778 ) | `181040` <br>( 2.113 ) | 2048 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `35188741` <br>( 1.3x ) | `577218` <br>( 1.778 ) | `181040` <br>( 2.113 ) | 4096 |  NCHW | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `12994287` <br>( 3.6x ) | `643548` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 128 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `9328702` <br>( 5.0x ) | `643540` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 256 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `10057881` <br>( 4.7x ) | `643542` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 512 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `19246969` <br>( 2.4x ) | `643550` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 1024 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `29272823` <br>( 1.6x ) | `643546` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 2048 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `57503515` <br>( 0.8x ) | `643540` <br>( 1.982 ) | `181040` <br>( 2.113 ) | 4096 |  NHWC | TVM | Autotuned | RV32GCV | 0 | Loop+SLP |
| `47005385` <br>( **Base** ) | `324658` <br>( **Base** ) | `85664` <br>( **Base** ) | 0 |  NHWC | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `17779199` <br>( 2.6x ) | `333730` <br>( 1.028 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17323033` <br>( 2.7x ) | `333732` <br>( 1.028 ) | `85664` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18578502` <br>( 2.5x ) | `333732` <br>( 1.028 ) | `85664` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `21919151` <br>( 2.1x ) | `333736` <br>( 1.028 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `25658687` <br>( 1.8x ) | `333732` <br>( 1.028 ) | `85664` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `40487526` <br>( 1.2x ) | `333732` <br>( 1.028 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13642079` <br>( 3.4x ) | `327544` <br>( 1.009 ) | `85664` <br>( 1.0 ) | 128 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10309462` <br>( 4.6x ) | `327542` <br>( 1.009 ) | `85664` <br>( 1.0 ) | 256 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9013091` <br>( 5.2x ) | `327546` <br>( 1.009 ) | `85664` <br>( 1.0 ) | 512 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8507581` <br>( 5.5x ) | `327546` <br>( 1.009 ) | `85664` <br>( 1.0 ) | 1024 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8462583` <br>( 5.6x ) | `327546` <br>( 1.009 ) | `85664` <br>( 1.0 ) | 2048 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8465972` <br>( 5.6x ) | `327546` <br>( 1.009 ) | `85664` <br>( 1.0 ) | 4096 |  NHWC | muRISCV-NN | Vector | RV32GCV | 0 | - |







## Original data

Click [here](Benchmarks-2024-03-02-TVM-LLVM-O3.csv) to download the raw files for this benchmark.