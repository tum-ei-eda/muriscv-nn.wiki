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






## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -Os, Target: spike_rv64 )



<a name="20241121-tflm-tflmi-llvm-os-spike_rv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `39715359` <br>( 0.4x ) | `143524` <br>( 0.865 ) | `38304` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `31996087` <br>( 0.5x ) | `148650` <br>( 0.896 ) | `38312` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `30075319` <br>( 0.5x ) | `148650` <br>( 0.896 ) | `38312` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `29114935` <br>( 0.5x ) | `148650` <br>( 0.896 ) | `38312` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `28636608` <br>( 0.5x ) | `148650` <br>( 0.896 ) | `38312` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `28636608` <br>( 0.5x ) | `148650` <br>( 0.896 ) | `38312` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `28638473` <br>( 0.5x ) | `148650` <br>( 0.896 ) | `38312` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `14702893` <br>( **Base** ) | `165840` <br>( **Base** ) | `38304` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `15064322` <br>( 1.0x ) | `165092` <br>( 0.995 ) | `38304` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `5820167` <br>( 2.5x ) | `173674` <br>( 1.047 ) | `38312` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `4782018` <br>( 3.1x ) | `173674` <br>( 1.047 ) | `38312` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `4264931` <br>( 3.4x ) | `173674` <br>( 1.047 ) | `38312` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `3964831` <br>( 3.7x ) | `173674` <br>( 1.047 ) | `38312` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `3964831` <br>( 3.7x ) | `173674` <br>( 1.047 ) | `38312` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `3968561` <br>( 3.7x ) | `173674` <br>( 1.047 ) | `38312` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `4074863` <br>( 3.6x ) | `167314` <br>( 1.009 ) | `38304` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2819847` <br>( 5.2x ) | `167314` <br>( 1.009 ) | `38304` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2142511` <br>( 6.9x ) | `167314` <br>( 1.009 ) | `38304` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2103380` <br>( 7.0x ) | `167314` <br>( 1.009 ) | `38304` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2103380` <br>( 7.0x ) | `167314` <br>( 1.009 ) | `38304` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2105245` <br>( 7.0x ) | `167314` <br>( 1.009 ) | `38304` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `6891442` <br>( 2.1x ) | `172540` <br>( 1.04 ) | `38312` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `5886365` <br>( 2.5x ) | `172540` <br>( 1.04 ) | `38312` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `5383949` <br>( 2.7x ) | `172540` <br>( 1.04 ) | `38312` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `5102382` <br>( 2.9x ) | `172540` <br>( 1.04 ) | `38312` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `5102382` <br>( 2.9x ) | `172540` <br>( 1.04 ) | `38312` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `5106112` <br>( 2.9x ) | `172540` <br>( 1.04 ) | `38312` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-os-spike_rv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `121111112` <br>( 0.5x ) | `184936` <br>( 0.927 ) | `71072` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `57755288` <br>( 1.0x ) | `190998` <br>( 0.957 ) | `71080` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `47301688` <br>( 1.2x ) | `190998` <br>( 0.957 ) | `71080` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `44787128` <br>( 1.2x ) | `190998` <br>( 0.957 ) | `71080` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `44324193` <br>( 1.3x ) | `190998` <br>( 0.957 ) | `71080` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `44324193` <br>( 1.3x ) | `190998` <br>( 0.957 ) | `71080` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `44326058` <br>( 1.3x ) | `190998` <br>( 0.957 ) | `71080` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `55734439` <br>( **Base** ) | `199526` <br>( **Base** ) | `71072` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `71528934` <br>( 0.8x ) | `198988` <br>( 0.997 ) | `71072` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `25734308` <br>( 2.2x ) | `208438` <br>( 1.045 ) | `71080` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `17771159` <br>( 3.1x ) | `208438` <br>( 1.045 ) | `71080` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `14040404` <br>( 4.0x ) | `208438` <br>( 1.045 ) | `71080` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `12339982` <br>( 4.5x ) | `208438` <br>( 1.045 ) | `71080` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `11510542` <br>( 4.8x ) | `208438` <br>( 1.045 ) | `71080` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `10892192` <br>( 5.1x ) | `208438` <br>( 1.045 ) | `71080` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15251347` <br>( 3.7x ) | `201744` <br>( 1.011 ) | `71072` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `9668147` <br>( 5.8x ) | `201744` <br>( 1.011 ) | `71072` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `7122307` <br>( 7.8x ) | `201744` <br>( 1.011 ) | `71072` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5882044` <br>( 9.5x ) | `201744` <br>( 1.011 ) | `71072` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4953780` <br>( 11.3x ) | `201744` <br>( 1.011 ) | `71072` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4706553` <br>( 11.8x ) | `201744` <br>( 1.011 ) | `71072` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `19802584` <br>( 2.8x ) | `207216` <br>( 1.039 ) | `71080` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `13510163` <br>( 4.1x ) | `207216` <br>( 1.039 ) | `71080` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `10560683` <br>( 5.3x ) | `207216` <br>( 1.039 ) | `71080` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `9218880` <br>( 6.0x ) | `207216` <br>( 1.039 ) | `71080` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `8563520` <br>( 6.5x ) | `207216` <br>( 1.039 ) | `71080` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `8075730` <br>( 6.9x ) | `207216` <br>( 1.039 ) | `71080` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-os-spike_rv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2782346` <br>( 0.6x ) | `338500` <br>( 0.983 ) | `21440` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `952434` <br>( 1.7x ) | `340860` <br>( 0.99 ) | `21440` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `689266` <br>( 2.4x ) | `340860` <br>( 0.99 ) | `21440` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `557682` <br>( 2.9x ) | `340860` <br>( 0.99 ) | `21440` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `491890` <br>( 3.3x ) | `340860` <br>( 0.99 ) | `21440` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `458994` <br>( 3.5x ) | `340860` <br>( 0.99 ) | `21440` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `456763` <br>( 3.6x ) | `340860` <br>( 0.99 ) | `21440` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `1627210` <br>( **Base** ) | `344186` <br>( **Base** ) | `21440` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `2972834` <br>( 0.5x ) | `344190` <br>( 1.0 ) | `21440` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `598831` <br>( 2.7x ) | `347900` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `481391` <br>( 3.4x ) | `347900` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `422671` <br>( 3.8x ) | `347900` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `393311` <br>( 4.1x ) | `347900` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `378631` <br>( 4.3x ) | `347900` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `376791` <br>( 4.3x ) | `347900` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1935500` <br>( 0.8x ) | `345820` <br>( 1.005 ) | `21440` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1817132` <br>( 0.9x ) | `345820` <br>( 1.005 ) | `21440` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1757948` <br>( 0.9x ) | `345820` <br>( 1.005 ) | `21440` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1728692` <br>( 0.9x ) | `345820` <br>( 1.005 ) | `21440` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1725008` <br>( 0.9x ) | `345820` <br>( 1.005 ) | `21440` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1723124` <br>( 0.9x ) | `345820` <br>( 1.005 ) | `21440` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `998546` <br>( 1.6x ) | `347904` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `700178` <br>( 2.3x ) | `347904` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `550994` <br>( 3.0x ) | `347904` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `476402` <br>( 3.4x ) | `347904` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `439106` <br>( 3.7x ) | `347904` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `434450` <br>( 3.7x ) | `347904` <br>( 1.011 ) | `21440` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-os-spike_rv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `104295252` <br>( 0.4x ) | `417166` <br>( 0.949 ) | `136608` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `67369502` <br>( 0.7x ) | `422292` <br>( 0.961 ) | `136616` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `61839390` <br>( 0.7x ) | `422292` <br>( 0.961 ) | `136616` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `59212574` <br>( 0.7x ) | `422292` <br>( 0.961 ) | `136616` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `58108391` <br>( 0.8x ) | `422292` <br>( 0.961 ) | `136616` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `57659047` <br>( 0.8x ) | `422292` <br>( 0.961 ) | `136616` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `57626320` <br>( 0.8x ) | `422292` <br>( 0.961 ) | `136616` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `43977423` <br>( **Base** ) | `439482` <br>( **Base** ) | `136608` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `44902157` <br>( 1.0x ) | `438734` <br>( 0.998 ) | `136608` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `18369155` <br>( 2.4x ) | `447316` <br>( 1.018 ) | `136616` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15392163` <br>( 2.9x ) | `447316` <br>( 1.018 ) | `136616` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13967868` <br>( 3.1x ) | `447316` <br>( 1.018 ) | `136616` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13441796` <br>( 3.3x ) | `447316` <br>( 1.018 ) | `136616` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13226184` <br>( 3.3x ) | `447316` <br>( 1.018 ) | `136616` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13211580` <br>( 3.3x ) | `447316` <br>( 1.018 ) | `136616` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13381911` <br>( 3.3x ) | `440956` <br>( 1.003 ) | `136608` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `10060855` <br>( 4.4x ) | `440956` <br>( 1.003 ) | `136608` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8769399` <br>( 5.0x ) | `440956` <br>( 1.003 ) | `136608` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8267260` <br>( 5.3x ) | `440956` <br>( 1.003 ) | `136608` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8219485` <br>( 5.4x ) | `440956` <br>( 1.003 ) | `136608` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8221350` <br>( 5.3x ) | `440956` <br>( 1.003 ) | `136608` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `21892523` <br>( 2.0x ) | `446182` <br>( 1.015 ) | `136616` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `18993515` <br>( 2.3x ) | `446182` <br>( 1.015 ) | `136616` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17606347` <br>( 2.5x ) | `446182` <br>( 1.015 ) | `136616` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `17082052` <br>( 2.6x ) | `446182` <br>( 1.015 ) | `136616` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16866396` <br>( 2.6x ) | `446182` <br>( 1.015 ) | `136616` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16851770` <br>( 2.6x ) | `446182` <br>( 1.015 ) | `136616` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TFLM-LLVM-Os-spike_rv64.csv) to download the raw files for this benchmark.