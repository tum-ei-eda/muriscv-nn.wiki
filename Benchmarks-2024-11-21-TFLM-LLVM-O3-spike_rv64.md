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






## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -O3, Target: spike_rv64 )



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv64-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `38220981` <br>( 0.4x ) | `151210` <br>( 0.884 ) | `38312` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `29524020` <br>( 0.5x ) | `161498` <br>( 0.944 ) | `38320` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `28115428` <br>( 0.5x ) | `161498` <br>( 0.944 ) | `38320` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `27317724` <br>( 0.5x ) | `161498` <br>( 0.944 ) | `38320` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `26965592` <br>( 0.5x ) | `161498` <br>( 0.944 ) | `38320` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `42750153` <br>( 0.3x ) | `161498` <br>( 0.944 ) | `38320` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `42748288` <br>( 0.3x ) | `161498` <br>( 0.944 ) | `38320` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `14667305` <br>( **Base** ) | `171092` <br>( **Base** ) | `38312` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `15003544` <br>( 1.0x ) | `171044` <br>( 1.0 ) | `38312` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `5159524` <br>( 2.8x ) | `192794` <br>( 1.127 ) | `38320` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `4736424` <br>( 3.1x ) | `192794` <br>( 1.127 ) | `38320` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `4412659` <br>( 3.3x ) | `192794` <br>( 1.127 ) | `38320` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `5158864` <br>( 2.8x ) | `192794` <br>( 1.127 ) | `38320` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13633342` <br>( 1.1x ) | `192794` <br>( 1.127 ) | `38320` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13631477` <br>( 1.1x ) | `192794` <br>( 1.127 ) | `38320` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `4062587` <br>( 3.6x ) | `173830` <br>( 1.016 ) | `38312` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2807619` <br>( 5.2x ) | `173830` <br>( 1.016 ) | `38312` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2130307` <br>( 6.9x ) | `173830` <br>( 1.016 ) | `38312` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2091188` <br>( 7.0x ) | `173830` <br>( 1.016 ) | `38312` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2091188` <br>( 7.0x ) | `173830` <br>( 1.016 ) | `38312` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `2093053` <br>( 7.0x ) | `173830` <br>( 1.016 ) | `38312` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `6560220` <br>( 2.2x ) | `193660` <br>( 1.132 ) | `38320` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `5888832` <br>( 2.5x ) | `193660` <br>( 1.132 ) | `38320` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `5552289` <br>( 2.6x ) | `193660` <br>( 1.132 ) | `38320` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `6635414` <br>( 2.2x ) | `193660` <br>( 1.132 ) | `38320` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15113672` <br>( 1.0x ) | `193660` <br>( 1.132 ) | `38320` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15111807` <br>( 1.0x ) | `193660` <br>( 1.132 ) | `38320` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv64-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `118582357` <br>( 0.5x ) | `191040` <br>( 0.935 ) | `71080` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `52636165` <br>( 1.1x ) | `203018` <br>( 0.994 ) | `71088` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `44969645` <br>( 1.2x ) | `203018` <br>( 0.994 ) | `71088` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `82543537` <br>( 0.7x ) | `203018` <br>( 0.994 ) | `71088` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `107245059` <br>( 0.5x ) | `203018` <br>( 0.994 ) | `71088` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `122521807` <br>( 0.5x ) | `203018` <br>( 0.994 ) | `71088` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `122521807` <br>( 0.5x ) | `203018` <br>( 0.994 ) | `71088` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `55593701` <br>( **Base** ) | `204290` <br>( **Base** ) | `71080` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `71341169` <br>( 0.8x ) | `204028` <br>( 0.999 ) | `71080` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `13511242` <br>( 4.1x ) | `228234` <br>( 1.117 ) | `71088` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `11074996` <br>( 5.0x ) | `228234` <br>( 1.117 ) | `71088` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13881658` <br>( 4.0x ) | `228234` <br>( 1.117 ) | `71088` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15363666` <br>( 3.6x ) | `228234` <br>( 1.117 ) | `71088` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `16036238` <br>( 3.5x ) | `228234` <br>( 1.117 ) | `71088` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `35226475` <br>( 1.6x ) | `228234` <br>( 1.117 ) | `71088` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `15147423` <br>( 3.7x ) | `207274` <br>( 1.015 ) | `71080` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `9564223` <br>( 5.8x ) | `207274` <br>( 1.015 ) | `71080` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `7018383` <br>( 7.9x ) | `207274` <br>( 1.015 ) | `71080` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `5778120` <br>( 9.6x ) | `207274` <br>( 1.015 ) | `71080` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4849856` <br>( 11.5x ) | `207274` <br>( 1.015 ) | `71080` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `4602629` <br>( 12.1x ) | `207274` <br>( 1.015 ) | `71080` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `16882088` <br>( 3.3x ) | `227764` <br>( 1.115 ) | `71088` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15847171` <br>( 3.5x ) | `227764` <br>( 1.115 ) | `71088` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16599560` <br>( 3.3x ) | `227764` <br>( 1.115 ) | `71088` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `16309880` <br>( 3.4x ) | `227764` <br>( 1.115 ) | `71088` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `15840770` <br>( 3.5x ) | `227764` <br>( 1.115 ) | `71088` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `42621407` <br>( 1.3x ) | `227764` <br>( 1.115 ) | `71088` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv64-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2781356` <br>( 0.6x ) | `339582` <br>( 0.984 ) | `21440` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `787134` <br>( 2.1x ) | `343354` <br>( 0.995 ) | `21440` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `613118` <br>( 2.7x ) | `343354` <br>( 0.995 ) | `21440` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `522654` <br>( 3.1x ) | `343354` <br>( 0.995 ) | `21440` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `477422` <br>( 3.4x ) | `343354` <br>( 0.995 ) | `21440` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `454806` <br>( 3.6x ) | `343354` <br>( 0.995 ) | `21440` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `2204550` <br>( 0.7x ) | `343354` <br>( 0.995 ) | `21440` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `1630665` <br>( **Base** ) | `345136` <br>( **Base** ) | `21440` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `2979690` <br>( 0.5x ) | `345140` <br>( 1.0 ) | `21440` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `550028` <br>( 3.0x ) | `350532` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `462956` <br>( 3.5x ) | `350532` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `417740` <br>( 3.9x ) | `350532` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `395132` <br>( 4.1x ) | `350532` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `383828` <br>( 4.2x ) | `350532` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1322357` <br>( 1.2x ) | `350532` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `1938907` <br>( 0.8x ) | `346416` <br>( 1.004 ) | `21440` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1820539` <br>( 0.9x ) | `346416` <br>( 1.004 ) | `21440` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1761355` <br>( 0.9x ) | `346416` <br>( 1.004 ) | `21440` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1732099` <br>( 0.9x ) | `346416` <br>( 1.004 ) | `21440` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1728415` <br>( 0.9x ) | `346416` <br>( 1.004 ) | `21440` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `1726531` <br>( 0.9x ) | `346416` <br>( 1.004 ) | `21440` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `782955` <br>( 2.1x ) | `350536` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `601675` <br>( 2.7x ) | `350536` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `507115` <br>( 3.2x ) | `350536` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `459835` <br>( 3.5x ) | `350536` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `436195` <br>( 3.7x ) | `350536` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `2354268` <br>( 0.7x ) | `350536` <br>( 1.016 ) | `21440` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |



<a name="20241121-tflm-tflmi-llvm-o3-spike_rv64-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `100751269` <br>( 0.4x ) | `424852` <br>( 0.955 ) | `136616` <br>( 1.0 ) | 0 | TFLM | Reference | RV64GC | 0 | - |
| `71104580` <br>( 0.6x ) | `435140` <br>( 0.978 ) | `136624` <br>( 1.0 ) | 128 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `68707812` <br>( 0.6x ) | `435140` <br>( 0.978 ) | `136624` <br>( 1.0 ) | 256 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `68539060` <br>( 0.6x ) | `435140` <br>( 0.978 ) | `136624` <br>( 1.0 ) | 512 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `74280540` <br>( 0.6x ) | `435140` <br>( 0.978 ) | `136624` <br>( 1.0 ) | 1024 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `80768121` <br>( 0.5x ) | `435140` <br>( 0.978 ) | `136624` <br>( 1.0 ) | 2048 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `106211610` <br>( 0.4x ) | `435140` <br>( 0.978 ) | `136624` <br>( 1.0 ) | 4096 | TFLM | Reference | RV64GCV | 0 | Loop+SLP |
| `43868312` <br>( **Base** ) | `444734` <br>( **Base** ) | `136616` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV64GC | 0 | - |
| `44684389` <br>( 1.0x ) | `444686` <br>( 1.0 ) | `136616` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV64GC | 0 | - |
| `16851584` <br>( 2.6x ) | `466436` <br>( 1.049 ) | `136624` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `16431200` <br>( 2.7x ) | `466436` <br>( 1.049 ) | `136624` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `17589992` <br>( 2.5x ) | `466436` <br>( 1.049 ) | `136624` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `20741801` <br>( 2.1x ) | `466436` <br>( 1.049 ) | `136624` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `24268847` <br>( 1.8x ) | `466436` <br>( 1.049 ) | `136624` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `38229904` <br>( 1.1x ) | `466436` <br>( 1.049 ) | `136624` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV64GCV | 0 | Loop+SLP |
| `13266657` <br>( 3.3x ) | `447472` <br>( 1.006 ) | `136616` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `9945673` <br>( 4.4x ) | `447472` <br>( 1.006 ) | `136616` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8654253` <br>( 5.1x ) | `447472` <br>( 1.006 ) | `136616` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8152132` <br>( 5.4x ) | `447472` <br>( 1.006 ) | `136616` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8104366` <br>( 5.4x ) | `447472` <br>( 1.006 ) | `136616` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `8106231` <br>( 5.4x ) | `447472` <br>( 1.006 ) | `136616` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV64GCV | 0 | - |
| `20404256` <br>( 2.1x ) | `467302` <br>( 1.051 ) | `136624` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `20126528` <br>( 2.2x ) | `467302` <br>( 1.051 ) | `136624` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `21644361` <br>( 2.0x ) | `467302` <br>( 1.051 ) | `136624` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `24796122` <br>( 1.8x ) | `467302` <br>( 1.051 ) | `136624` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `28323144` <br>( 1.5x ) | `467302` <br>( 1.051 ) | `136624` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |
| `42284189` <br>( 1.0x ) | `467302` <br>( 1.051 ) | `136624` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV64GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-21-TFLM-LLVM-O3-spike_rv64.csv) to download the raw files for this benchmark.