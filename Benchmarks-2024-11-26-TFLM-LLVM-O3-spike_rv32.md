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

- TFLM :  `8eb6b23de4470d6a8da3131650d6a67514dfa130`




### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -O3, Target: spike_rv32 )



<a name="20241126-tflm-tflmi-llvm-o3-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `38583516.0` <br>( 0.4x ) | `159832` <br>( 0.893 ) | `36084` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `28766247.0` <br>( 0.5x ) | `175122` <br>( 0.978 ) | `36092` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `27360974.0` <br>( 0.6x ) | `175378` <br>( 0.98 ) | `36092` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `26656775.0` <br>( 0.6x ) | `175724` <br>( 0.981 ) | `36092` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `26302901.0` <br>( 0.6x ) | `175982` <br>( 0.983 ) | `36092` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `42149645.0` <br>( 0.4x ) | `176202` <br>( 0.984 ) | `36092` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `42156427.0` <br>( 0.4x ) | `177162` <br>( 0.989 ) | `36092` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15103433.0` <br>( **Base** ) | `179046` <br>( **Base** ) | `36084` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `14903933.0` <br>( 1.0x ) | `178834` <br>( 0.999 ) | `36084` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `5347285.0` <br>( 2.8x ) | `197814` <br>( 1.105 ) | `36092` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4930949.0` <br>( 3.1x ) | `198138` <br>( 1.107 ) | `36092` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4612940.0` <br>( 3.3x ) | `198392` <br>( 1.108 ) | `36092` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5360735.0` <br>( 2.8x ) | `198540` <br>( 1.109 ) | `36092` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13835200.0` <br>( 1.1x ) | `198650` <br>( 1.109 ) | `36092` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13828301.0` <br>( 1.1x ) | `199218` <br>( 1.113 ) | `36092` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4064607.0` <br>( 3.7x ) | `181424` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2809645.0` <br>( 5.4x ) | `181452` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2132335.0` <br>( 7.1x ) | `181416` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2091351.0` <br>( 7.2x ) | `181454` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2094742.0` <br>( 7.2x ) | `181454` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2098133.0` <br>( 7.2x ) | `181454` <br>( 1.013 ) | `36084` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `6398459.0` <br>( 2.4x ) | `198508` <br>( 1.109 ) | `36092` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5432019.0` <br>( 2.8x ) | `198804` <br>( 1.11 ) | `36092` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5097002.0` <br>( 3.0x ) | `199066` <br>( 1.112 ) | `36092` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6181653.0` <br>( 2.4x ) | `199214` <br>( 1.113 ) | `36092` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `14648560.0` <br>( 1.0x ) | `199306` <br>( 1.113 ) | `36092` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `14651951.0` <br>( 1.0x ) | `199874` <br>( 1.116 ) | `36092` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-o3-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `120042844.0` <br>( 0.5x ) | `200020` <br>( 0.941 ) | `68852` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `52315145.0` <br>( 1.1x ) | `217084` <br>( 1.021 ) | `68860` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44654160.0` <br>( 1.3x ) | `217438` <br>( 1.023 ) | `68860` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `82961728.0` <br>( 0.7x ) | `218012` <br>( 1.026 ) | `68860` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `107873026.0` <br>( 0.5x ) | `218392` <br>( 1.027 ) | `68860` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `123206621.0` <br>( 0.5x ) | `218732` <br>( 1.029 ) | `68860` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `123223693.0` <br>( 0.5x ) | `220132` <br>( 1.036 ) | `68860` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `56212127.0` <br>( **Base** ) | `212558` <br>( **Base** ) | `68848` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `72277759.0` <br>( 0.8x ) | `212186` <br>( 0.998 ) | `68848` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `11808236.0` <br>( 4.8x ) | `234276` <br>( 1.102 ) | `68856` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11356182.0` <br>( 4.9x ) | `234614` <br>( 1.104 ) | `68856` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14221400.0` <br>( 4.0x ) | `235128` <br>( 1.106 ) | `68856` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15712058.0` <br>( 3.6x ) | `235418` <br>( 1.108 ) | `68856` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16394497.0` <br>( 3.4x ) | `235672` <br>( 1.109 ) | `68856` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `35580201.0` <br>( 1.6x ) | `236666` <br>( 1.113 ) | `68856` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15153355.0` <br>( 3.7x ) | `215228` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9570159.0` <br>( 5.9x ) | `215248` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7024321.0` <br>( 8.0x ) | `215212` <br>( 1.012 ) | `68848` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5782193.0` <br>( 9.7x ) | `215250` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4857320.0` <br>( 11.6x ) | `215250` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4611619.0` <br>( 12.2x ) | `215250` <br>( 1.013 ) | `68848` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `17594933.0` <br>( 3.2x ) | `233742` <br>( 1.1 ) | `68856` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16562252.0` <br>( 3.4x ) | `234080` <br>( 1.101 ) | `68856` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17328032.0` <br>( 3.2x ) | `234598` <br>( 1.104 ) | `68856` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17041373.0` <br>( 3.3x ) | `234888` <br>( 1.105 ) | `68856` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16582090.0` <br>( 3.4x ) | `235142` <br>( 1.106 ) | `68856` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `43363339.0` <br>( 1.3x ) | `236136` <br>( 1.111 ) | `68856` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-o3-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2804439.0` <br>( 0.6x ) | `345800` <br>( 0.983 ) | `19372` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `800177.0` <br>( 2.1x ) | `349262` <br>( 0.993 ) | `19372` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `626673.0` <br>( 2.7x ) | `349358` <br>( 0.993 ) | `19372` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `531064.0` <br>( 3.2x ) | `349482` <br>( 0.994 ) | `19372` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `487504.0` <br>( 3.5x ) | `349614` <br>( 0.994 ) | `19372` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `464888.0` <br>( 3.6x ) | `349714` <br>( 0.994 ) | `19372` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `2220296.0` <br>( 0.8x ) | `349824` <br>( 0.995 ) | `19372` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1689644.0` <br>( **Base** ) | `351696` <br>( **Base** ) | `19372` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `3038990.0` <br>( 0.6x ) | `351698` <br>( 1.0 ) | `19372` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `552790.0` <br>( 3.1x ) | `356752` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `465571.0` <br>( 3.6x ) | `356830` <br>( 1.015 ) | `19372` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `420360.0` <br>( 4.0x ) | `356904` <br>( 1.015 ) | `19372` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `402900.0` <br>( 4.2x ) | `356998` <br>( 1.015 ) | `19372` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `391588.0` <br>( 4.3x ) | `357060` <br>( 1.015 ) | `19372` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1328532.0` <br>( 1.3x ) | `357124` <br>( 1.015 ) | `19372` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1937850.0` <br>( 0.9x ) | `352802` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1821170.0` <br>( 0.9x ) | `352788` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1762829.0` <br>( 1.0x ) | `352756` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1733984.0` <br>( 1.0x ) | `352794` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1730353.0` <br>( 1.0x ) | `352794` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1728497.0` <br>( 1.0x ) | `352794` <br>( 1.003 ) | `19372` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `789422.0` <br>( 2.1x ) | `356754` <br>( 1.014 ) | `19372` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `607480.0` <br>( 2.8x ) | `356832` <br>( 1.015 ) | `19372` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `512931.0` <br>( 3.3x ) | `356906` <br>( 1.015 ) | `19372` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `470794.0` <br>( 3.6x ) | `357000` <br>( 1.015 ) | `19372` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `447157.0` <br>( 3.8x ) | `357062` <br>( 1.015 ) | `19372` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `2357596.0` <br>( 0.7x ) | `357126` <br>( 1.015 ) | `19372` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-o3-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `101694057.0` <br>( 0.4x ) | `433474` <br>( 0.958 ) | `134388` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `69591099.0` <br>( 0.6x ) | `448764` <br>( 0.991 ) | `134396` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `67271682.0` <br>( 0.7x ) | `449020` <br>( 0.992 ) | `134396` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `67391392.0` <br>( 0.7x ) | `449366` <br>( 0.993 ) | `134396` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `73186430.0` <br>( 0.6x ) | `449624` <br>( 0.993 ) | `134396` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `79704928.0` <br>( 0.6x ) | `449844` <br>( 0.994 ) | `134396` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `105202232.0` <br>( 0.4x ) | `450572` <br>( 0.995 ) | `134396` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45215610.0` <br>( **Base** ) | `452688` <br>( **Base** ) | `134388` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `44844965.0` <br>( 1.0x ) | `452476` <br>( 1.0 ) | `134388` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `17462016.0` <br>( 2.6x ) | `471456` <br>( 1.041 ) | `134396` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17039215.0` <br>( 2.7x ) | `471780` <br>( 1.042 ) | `134396` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18215342.0` <br>( 2.5x ) | `472034` <br>( 1.043 ) | `134396` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `21361663.0` <br>( 2.1x ) | `472182` <br>( 1.043 ) | `134396` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `24888125.0` <br>( 1.8x ) | `472292` <br>( 1.043 ) | `134396` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `38847252.0` <br>( 1.2x ) | `473140` <br>( 1.045 ) | `134396` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13253929.0` <br>( 3.4x ) | `455066` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9932959.0` <br>( 4.6x ) | `455094` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8641538.0` <br>( 5.2x ) | `455058` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8137559.0` <br>( 5.6x ) | `455096` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8093184.0` <br>( 5.6x ) | `455096` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8096575.0` <br>( 5.6x ) | `455096` <br>( 1.005 ) | `134388` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `20281829.0` <br>( 2.2x ) | `472150` <br>( 1.043 ) | `134396` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `19155334.0` <br>( 2.4x ) | `472446` <br>( 1.044 ) | `134396` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `20670053.0` <br>( 2.2x ) | `472708` <br>( 1.044 ) | `134396` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `23816347.0` <br>( 1.9x ) | `472856` <br>( 1.045 ) | `134396` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `27334446.0` <br>( 1.7x ) | `472948` <br>( 1.045 ) | `134396` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `41293548.0` <br>( 1.1x ) | `473796` <br>( 1.047 ) | `134396` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TFLM-LLVM-O3-spike_rv32.csv) to download the raw files for this benchmark.