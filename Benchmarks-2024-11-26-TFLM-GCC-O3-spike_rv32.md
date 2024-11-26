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

- TFLM :  `8eb6b23de4470d6a8da3131650d6a67514dfa130`




### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes






## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -O3, Target: spike_rv32 )



<a name="20241126-tflm-tflmi-gcc-o3-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `54363848.0` <br>( 0.3x ) | `148424` <br>( 0.821 ) | `36144` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `34476456.0` <br>( 0.4x ) | `156946` <br>( 0.868 ) | `36200` <br>( 1.001 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31869936.0` <br>( 0.5x ) | `157292` <br>( 0.87 ) | `36204` <br>( 1.001 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31219427.0` <br>( 0.5x ) | `158376` <br>( 0.876 ) | `36204` <br>( 1.001 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30534285.0` <br>( 0.5x ) | `159520` <br>( 0.882 ) | `36204` <br>( 1.001 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30144995.0` <br>( 0.5x ) | `160716` <br>( 0.889 ) | `36200` <br>( 1.001 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `29803625.0` <br>( 0.5x ) | `162722` <br>( 0.9 ) | `36176` <br>( 1.001 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15060815.0` <br>( **Base** ) | `180806` <br>( **Base** ) | `36152` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `15088048.0` <br>( 1.0x ) | `178130` <br>( 0.985 ) | `36152` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `8093709.0` <br>( 1.9x ) | `203012` <br>( 1.123 ) | `36216` <br>( 1.002 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6685275.0` <br>( 2.3x ) | `202958` <br>( 1.123 ) | `36220` <br>( 1.002 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6004861.0` <br>( 2.5x ) | `209620` <br>( 1.159 ) | `36220` <br>( 1.002 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5682416.0` <br>( 2.7x ) | `221040` <br>( 1.223 ) | `36220` <br>( 1.002 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5497499.0` <br>( 2.7x ) | `247540` <br>( 1.369 ) | `36216` <br>( 1.002 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5494123.0` <br>( 2.7x ) | `302598` <br>( 1.674 ) | `36192` <br>( 1.001 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `7989645.0` <br>( 1.9x ) | `183112` <br>( 1.013 ) | `36152` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5446551.0` <br>( 2.8x ) | `183112` <br>( 1.013 ) | `36152` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3931921.0` <br>( 3.8x ) | `183112` <br>( 1.013 ) | `36152` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3897348.0` <br>( 3.9x ) | `183112` <br>( 1.013 ) | `36152` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3897348.0` <br>( 3.9x ) | `183112` <br>( 1.013 ) | `36152` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3904130.0` <br>( 3.9x ) | `183112` <br>( 1.013 ) | `36152` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7134408.0` <br>( 2.1x ) | `200698` <br>( 1.11 ) | `36216` <br>( 1.002 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5293706.0` <br>( 2.8x ) | `200606` <br>( 1.11 ) | `36220` <br>( 1.002 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `4261290.0` <br>( 3.5x ) | `207268` <br>( 1.146 ) | `36220` <br>( 1.002 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3910675.0` <br>( 3.9x ) | `218688` <br>( 1.21 ) | `36220` <br>( 1.002 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3687391.0` <br>( 4.1x ) | `245188` <br>( 1.356 ) | `36216` <br>( 1.002 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3704454.0` <br>( 4.1x ) | `300258` <br>( 1.661 ) | `36192` <br>( 1.001 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-gcc-o3-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `172295593.0` <br>( 0.3x ) | `196904` <br>( 0.905 ) | `68916` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `67905087.0` <br>( 0.8x ) | `210674` <br>( 0.969 ) | `68980` <br>( 1.001 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `53031626.0` <br>( 1.0x ) | `211398` <br>( 0.972 ) | `68984` <br>( 1.001 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `47125467.0` <br>( 1.2x ) | `214156` <br>( 0.985 ) | `68984` <br>( 1.001 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45091198.0` <br>( 1.2x ) | `216022` <br>( 0.993 ) | `68984` <br>( 1.001 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44753023.0` <br>( 1.2x ) | `218252` <br>( 1.004 ) | `68980` <br>( 1.001 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44036761.0` <br>( 1.2x ) | `221856` <br>( 1.02 ) | `68956` <br>( 1.001 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `54559765.0` <br>( **Base** ) | `217464` <br>( **Base** ) | `68908` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `72393197.0` <br>( 0.8x ) | `216724` <br>( 0.997 ) | `68908` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `18041661.0` <br>( 3.0x ) | `249354` <br>( 1.147 ) | `68980` <br>( 1.001 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11533301.0` <br>( 4.7x ) | `242486` <br>( 1.115 ) | `68984` <br>( 1.001 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `8332992.0` <br>( 6.5x ) | `245616` <br>( 1.129 ) | `68984` <br>( 1.001 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6860235.0` <br>( 8.0x ) | `247026` <br>( 1.136 ) | `68984` <br>( 1.001 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `6163500.0` <br>( 8.9x ) | `248778` <br>( 1.144 ) | `68980` <br>( 1.001 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5850418.0` <br>( 9.3x ) | `251434` <br>( 1.156 ) | `68956` <br>( 1.001 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `32167007.0` <br>( 1.7x ) | `224760` <br>( 1.034 ) | `68908` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `19763011.0` <br>( 2.8x ) | `224760` <br>( 1.034 ) | `68908` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `14136501.0` <br>( 3.9x ) | `224760` <br>( 1.034 ) | `68908` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `11394884.0` <br>( 4.8x ) | `224760` <br>( 1.034 ) | `68908` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9218540.0` <br>( 5.9x ) | `224760` <br>( 1.034 ) | `68908` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8638398.0` <br>( 6.3x ) | `224760` <br>( 1.034 ) | `68908` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `29171367.0` <br>( 1.9x ) | `248602` <br>( 1.143 ) | `68980` <br>( 1.001 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17067706.0` <br>( 3.2x ) | `241734` <br>( 1.112 ) | `68984` <br>( 1.001 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `10956464.0` <br>( 5.0x ) | `244864` <br>( 1.126 ) | `68984` <br>( 1.001 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `8093209.0` <br>( 6.7x ) | `246274` <br>( 1.132 ) | `68984` <br>( 1.001 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6789234.0` <br>( 8.0x ) | `248026` <br>( 1.141 ) | `68980` <br>( 1.001 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `6151842.0` <br>( 8.9x ) | `250682` <br>( 1.153 ) | `68956` <br>( 1.001 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-gcc-o3-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2784194.0` <br>( 0.6x ) | `340620` <br>( 0.978 ) | `19424` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `1232013.0` <br>( 1.3x ) | `343596` <br>( 0.987 ) | `19428` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `835955.0` <br>( 2.0x ) | `343614` <br>( 0.987 ) | `19428` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `638570.0` <br>( 2.6x ) | `344052` <br>( 0.988 ) | `19428` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `534694.0` <br>( 3.1x ) | `344468` <br>( 0.989 ) | `19428` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `485380.0` <br>( 3.4x ) | `344926` <br>( 0.991 ) | `19428` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `460708.0` <br>( 3.6x ) | `345668` <br>( 0.993 ) | `19424` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1648267.0` <br>( **Base** ) | `348140` <br>( **Base** ) | `19424` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `2728325.0` <br>( 0.6x ) | `348142` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `726502.0` <br>( 2.3x ) | `349172` <br>( 1.003 ) | `19428` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `544912.0` <br>( 3.0x ) | `348766` <br>( 1.002 ) | `19428` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `454495.0` <br>( 3.6x ) | `348998` <br>( 1.002 ) | `19428` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `409282.0` <br>( 4.0x ) | `349202` <br>( 1.003 ) | `19428` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `398968.0` <br>( 4.1x ) | `349428` <br>( 1.004 ) | `19428` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `380515.0` <br>( 4.3x ) | `349810` <br>( 1.005 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1993404.0` <br>( 0.8x ) | `351934` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1745390.0` <br>( 0.9x ) | `351934` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1621383.0` <br>( 1.0x ) | `351934` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1560047.0` <br>( 1.1x ) | `351934` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1555722.0` <br>( 1.1x ) | `351934` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1555172.0` <br>( 1.1x ) | `351934` <br>( 1.011 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1221483.0` <br>( 1.3x ) | `349174` <br>( 1.003 ) | `19428` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `808554.0` <br>( 2.0x ) | `348768` <br>( 1.002 ) | `19428` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `602899.0` <br>( 2.7x ) | `349000` <br>( 1.002 ) | `19428` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `500104.0` <br>( 3.3x ) | `349204` <br>( 1.003 ) | `19428` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `460999.0` <br>( 3.6x ) | `349430` <br>( 1.004 ) | `19428` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `428147.0` <br>( 3.8x ) | `349812` <br>( 1.005 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-gcc-o3-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `140036503.0` <br>( 0.3x ) | `422066` <br>( 0.929 ) | `134448` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `77531620.0` <br>( 0.6x ) | `430588` <br>( 0.947 ) | `134504` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `69387094.0` <br>( 0.7x ) | `430934` <br>( 0.948 ) | `134508` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `66085799.0` <br>( 0.7x ) | `432018` <br>( 0.951 ) | `134508` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `64123882.0` <br>( 0.7x ) | `433162` <br>( 0.953 ) | `134508` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63218733.0` <br>( 0.7x ) | `434358` <br>( 0.956 ) | `134504` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `62122887.0` <br>( 0.7x ) | `436364` <br>( 0.96 ) | `134480` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45259044.0` <br>( **Base** ) | `454448` <br>( **Base** ) | `134456` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `45599828.0` <br>( 1.0x ) | `451772` <br>( 0.994 ) | `134456` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `25091654.0` <br>( 1.8x ) | `476662` <br>( 1.049 ) | `134520` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `21026264.0` <br>( 2.2x ) | `476608` <br>( 1.049 ) | `134524` <br>( 1.001 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `19035801.0` <br>( 2.4x ) | `483270` <br>( 1.063 ) | `134524` <br>( 1.001 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18108838.0` <br>( 2.5x ) | `494674` <br>( 1.089 ) | `134524` <br>( 1.001 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17730388.0` <br>( 2.6x ) | `521174` <br>( 1.147 ) | `134520` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17581231.0` <br>( 2.6x ) | `576248` <br>( 1.268 ) | `134496` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `25430449.0` <br>( 1.8x ) | `456754` <br>( 1.005 ) | `134456` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `18543026.0` <br>( 2.4x ) | `456754` <br>( 1.005 ) | `134456` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `15914790.0` <br>( 2.8x ) | `456754` <br>( 1.005 ) | `134456` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `14813451.0` <br>( 3.1x ) | `456754` <br>( 1.005 ) | `134456` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `14723422.0` <br>( 3.1x ) | `456754` <br>( 1.005 ) | `134456` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `14730204.0` <br>( 3.1x ) | `456754` <br>( 1.005 ) | `134456` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `22137934.0` <br>( 2.0x ) | `474348` <br>( 1.044 ) | `134520` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17072508.0` <br>( 2.7x ) | `474256` <br>( 1.044 ) | `134524` <br>( 1.001 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `14168099.0` <br>( 3.2x ) | `480918` <br>( 1.058 ) | `134524` <br>( 1.001 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `13159922.0` <br>( 3.4x ) | `492322` <br>( 1.083 ) | `134524` <br>( 1.001 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `12786564.0` <br>( 3.5x ) | `518822` <br>( 1.142 ) | `134520` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `12651382.0` <br>( 3.6x ) | `573908` <br>( 1.263 ) | `134496` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TFLM-GCC-O3-spike_rv32.csv) to download the raw files for this benchmark.