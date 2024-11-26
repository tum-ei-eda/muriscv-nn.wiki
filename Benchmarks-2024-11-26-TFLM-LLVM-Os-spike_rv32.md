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






## Results (Framework: tflm, Backend: tflmi, Toolchain: llvm, Flags: -Os, Target: spike_rv32 )



<a name="20241126-tflm-tflmi-llvm-os-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `39294338.0` <br>( 0.4x ) | `149588` <br>( 0.862 ) | `36060` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `33489638.0` <br>( 0.5x ) | `155628` <br>( 0.897 ) | `36068` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `31696974.0` <br>( 0.5x ) | `155648` <br>( 0.897 ) | `36068` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30800724.0` <br>( 0.5x ) | `155932` <br>( 0.899 ) | `36068` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30352565.0` <br>( 0.5x ) | `156266` <br>( 0.9 ) | `36068` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30350820.0` <br>( 0.5x ) | `156470` <br>( 0.902 ) | `36068` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `30359365.0` <br>( 0.5x ) | `156870` <br>( 0.904 ) | `36068` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `15085053.0` <br>( **Base** ) | `173538` <br>( **Base** ) | `36060` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `14948926.0` <br>( 1.0x ) | `172684` <br>( 0.995 ) | `36060` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `6143104.0` <br>( 2.5x ) | `184606` <br>( 1.064 ) | `36068` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `5140439.0` <br>( 2.9x ) | `184652` <br>( 1.064 ) | `36068` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4644341.0` <br>( 3.2x ) | `184770` <br>( 1.065 ) | `36068` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351870.0` <br>( 3.5x ) | `184978` <br>( 1.066 ) | `36068` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4351873.0` <br>( 3.5x ) | `185074` <br>( 1.066 ) | `36068` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4358658.0` <br>( 3.5x ) | `185366` <br>( 1.068 ) | `36068` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4083226.0` <br>( 3.7x ) | `174750` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2828248.0` <br>( 5.3x ) | `174672` <br>( 1.007 ) | `36060` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2150930.0` <br>( 7.0x ) | `174612` <br>( 1.006 ) | `36060` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2109942.0` <br>( 7.1x ) | `174646` <br>( 1.006 ) | `36060` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2113333.0` <br>( 7.1x ) | `174646` <br>( 1.006 ) | `36060` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2116724.0` <br>( 7.1x ) | `174646` <br>( 1.006 ) | `36060` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `6887271.0` <br>( 2.2x ) | `183430` <br>( 1.057 ) | `36068` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5618070.0` <br>( 2.7x ) | `183436` <br>( 1.057 ) | `36068` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `5134467.0` <br>( 2.9x ) | `183554` <br>( 1.058 ) | `36068` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `4864889.0` <br>( 3.1x ) | `183762` <br>( 1.059 ) | `36068` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `4864892.0` <br>( 3.1x ) | `183858` <br>( 1.059 ) | `36068` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `4871677.0` <br>( 3.1x ) | `184150` <br>( 1.061 ) | `36068` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-os-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `121053207.0` <br>( 0.5x ) | `191310` <br>( 0.922 ) | `68828` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `56884504.0` <br>( 1.0x ) | `197300` <br>( 0.951 ) | `68836` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `47127682.0` <br>( 1.2x ) | `197402` <br>( 0.952 ) | `68836` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44786238.0` <br>( 1.3x ) | `197914` <br>( 0.954 ) | `68836` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44352470.0` <br>( 1.3x ) | `198388` <br>( 0.956 ) | `68836` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44345607.0` <br>( 1.3x ) | `198714` <br>( 0.958 ) | `68836` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `44349034.0` <br>( 1.3x ) | `199234` <br>( 0.961 ) | `68836` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `56367181.0` <br>( **Base** ) | `207426` <br>( **Base** ) | `68824` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `72412283.0` <br>( 0.8x ) | `206780` <br>( 0.997 ) | `68824` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `26152356.0` <br>( 2.2x ) | `218724` <br>( 1.054 ) | `68832` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `18287589.0` <br>( 3.1x ) | `218764` <br>( 1.055 ) | `68832` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14601103.0` <br>( 3.9x ) | `219150` <br>( 1.057 ) | `68832` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12930241.0` <br>( 4.4x ) | `219526` <br>( 1.058 ) | `68832` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `12111071.0` <br>( 4.7x ) | `219766` <br>( 1.059 ) | `68832` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `11488048.0` <br>( 4.9x ) | `220206` <br>( 1.062 ) | `68832` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15252975.0` <br>( 3.7x ) | `209352` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9669655.0` <br>( 5.8x ) | `209286` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `7123918.0` <br>( 7.9x ) | `209226` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5881773.0` <br>( 9.6x ) | `209260` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4956900.0` <br>( 11.4x ) | `209260` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `4711199.0` <br>( 12.0x ) | `209260` <br>( 1.009 ) | `68824` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `20452521.0` <br>( 2.8x ) | `217448` <br>( 1.048 ) | `68832` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `14356883.0` <br>( 3.9x ) | `217488` <br>( 1.049 ) | `68832` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `11499710.0` <br>( 4.9x ) | `217874` <br>( 1.05 ) | `68832` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `10206614.0` <br>( 5.5x ) | `218250` <br>( 1.052 ) | `68832` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `9566619.0` <br>( 5.9x ) | `218490` <br>( 1.053 ) | `68832` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `9092126.0` <br>( 6.2x ) | `218930` <br>( 1.055 ) | `68832` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-os-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2797804.0` <br>( 0.6x ) | `344894` <br>( 0.983 ) | `19364` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `899257.0` <br>( 1.9x ) | `346920` <br>( 0.989 ) | `19364` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `669015.0` <br>( 2.5x ) | `346874` <br>( 0.989 ) | `19364` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `559064.0` <br>( 3.0x ) | `346992` <br>( 0.989 ) | `19364` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `501526.0` <br>( 3.4x ) | `347186` <br>( 0.99 ) | `19364` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `472772.0` <br>( 3.6x ) | `347270` <br>( 0.99 ) | `19364` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `472609.0` <br>( 3.6x ) | `347354` <br>( 0.99 ) | `19364` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1684522.0` <br>( **Base** ) | `350746` <br>( **Base** ) | `19364` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `3037192.0` <br>( 0.6x ) | `350748` <br>( 1.0 ) | `19364` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `594011.0` <br>( 2.8x ) | `354846` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `480091.0` <br>( 3.5x ) | `354770` <br>( 1.011 ) | `19364` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `423131.0` <br>( 4.0x ) | `354824` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `394651.0` <br>( 4.3x ) | `354976` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `375266.0` <br>( 4.5x ) | `355024` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `373482.0` <br>( 4.5x ) | `355072` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1941171.0` <br>( 0.9x ) | `352266` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1824490.0` <br>( 0.9x ) | `352216` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1766151.0` <br>( 1.0x ) | `352178` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1737304.0` <br>( 1.0x ) | `352212` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1733673.0` <br>( 1.0x ) | `352212` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1731817.0` <br>( 1.0x ) | `352212` <br>( 1.004 ) | `19364` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `927993.0` <br>( 1.8x ) | `354848` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `666041.0` <br>( 2.5x ) | `354772` <br>( 1.011 ) | `19364` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `535065.0` <br>( 3.1x ) | `354826` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `464432.0` <br>( 3.6x ) | `354978` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `431688.0` <br>( 3.9x ) | `355026` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `427600.0` <br>( 3.9x ) | `355074` <br>( 1.012 ) | `19364` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-llvm-os-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `103599763.0` <br>( 0.4x ) | `423230` <br>( 0.946 ) | `134364` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `72374386.0` <br>( 0.6x ) | `429270` <br>( 0.96 ) | `134372` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `67212897.0` <br>( 0.7x ) | `429290` <br>( 0.96 ) | `134372` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `64761379.0` <br>( 0.7x ) | `429574` <br>( 0.961 ) | `134372` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63728987.0` <br>( 0.7x ) | `429908` <br>( 0.961 ) | `134372` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63307692.0` <br>( 0.7x ) | `430112` <br>( 0.962 ) | `134372` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `63278997.0` <br>( 0.7x ) | `430512` <br>( 0.963 ) | `134372` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `45191831.0` <br>( **Base** ) | `447180` <br>( **Base** ) | `134364` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `45007628.0` <br>( 1.0x ) | `446326` <br>( 0.998 ) | `134364` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `19573301.0` <br>( 2.3x ) | `458248` <br>( 1.025 ) | `134372` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `16706988.0` <br>( 2.7x ) | `458294` <br>( 1.025 ) | `134372` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15338952.0` <br>( 2.9x ) | `458412` <br>( 1.025 ) | `134372` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14832871.0` <br>( 3.0x ) | `458620` <br>( 1.026 ) | `134372` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14626372.0` <br>( 3.1x ) | `458716` <br>( 1.026 ) | `134372` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `14615697.0` <br>( 3.1x ) | `459008` <br>( 1.026 ) | `134372` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `13372761.0` <br>( 3.4x ) | `448392` <br>( 1.003 ) | `134364` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10051761.0` <br>( 4.5x ) | `448314` <br>( 1.003 ) | `134364` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8760333.0` <br>( 5.2x ) | `448254` <br>( 1.002 ) | `134364` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8256343.0` <br>( 5.5x ) | `448288` <br>( 1.002 ) | `134364` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8211965.0` <br>( 5.5x ) | `448288` <br>( 1.002 ) | `134364` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8215356.0` <br>( 5.5x ) | `448288` <br>( 1.002 ) | `134364` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `22478255.0` <br>( 2.0x ) | `457072` <br>( 1.022 ) | `134372` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `18853462.0` <br>( 2.4x ) | `457078` <br>( 1.022 ) | `134372` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17526745.0` <br>( 2.6x ) | `457196` <br>( 1.022 ) | `134372` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17025843.0` <br>( 2.7x ) | `457404` <br>( 1.023 ) | `134372` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16819274.0` <br>( 2.7x ) | `457500` <br>( 1.023 ) | `134372` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `16808593.0` <br>( 2.7x ) | `457792` <br>( 1.024 ) | `134372` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TFLM-LLVM-Os-spike_rv32.csv) to download the raw files for this benchmark.