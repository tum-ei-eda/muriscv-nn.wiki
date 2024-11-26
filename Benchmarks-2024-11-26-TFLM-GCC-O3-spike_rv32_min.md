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






## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -O3, Target: spike_rv32_min )



<a name="20241126-tflm-tflmi-gcc-o3-spike_rv32_min-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `53676902.0` <br>( 0.3x ) | `205856` <br>( 0.822 ) | `36200` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `34688090.0` <br>( 0.4x ) | `215244` <br>( 0.86 ) | `36216` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `215224` <br>( 0.859 ) | `36220` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `216508` <br>( 0.865 ) | `36220` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `217664` <br>( 0.869 ) | `36220` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `218880` <br>( 0.874 ) | `36216` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `220996` <br>( 0.882 ) | `36200` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `15076249.0` <br>( **Base** ) | `250428` <br>( **Base** ) | `36208` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `15115685.0` <br>( 1.0x ) | `247156` <br>( 0.987 ) | `36208` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `8104142.0` <br>( 1.9x ) | `274724` <br>( 1.097 ) | `36232` <br>( 1.001 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `274180` <br>( 1.095 ) | `36236` <br>( 1.001 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `281752` <br>( 1.125 ) | `36236` <br>( 1.001 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `294708` <br>( 1.177 ) | `36236` <br>( 1.001 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `324588` <br>( 1.296 ) | `36232` <br>( 1.001 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `387140` <br>( 1.546 ) | `36216` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `8029703.0` <br>( 1.9x ) | `254044` <br>( 1.014 ) | `36208` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `254044` <br>( 1.014 ) | `36208` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `254044` <br>( 1.014 ) | `36208` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `254044` <br>( 1.014 ) | `36208` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `254044` <br>( 1.014 ) | `36208` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `254044` <br>( 1.014 ) | `36208` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `271880` <br>( 1.086 ) | `36232` <br>( 1.001 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `271252` <br>( 1.083 ) | `36236` <br>( 1.001 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `278824` <br>( 1.113 ) | `36236` <br>( 1.001 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `291780` <br>( 1.165 ) | `36236` <br>( 1.001 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `321660` <br>( 1.284 ) | `36232` <br>( 1.001 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `384244` <br>( 1.534 ) | `36216` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-gcc-o3-spike_rv32_min-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `170539889.0` <br>( 0.3x ) | `258472` <br>( 0.901 ) | `68972` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `-` <br>( ?x ) | `272256` <br>( 0.949 ) | `68996` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `272596` <br>( 0.95 ) | `69000` <br>( 1.001 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `275664` <br>( 0.961 ) | `69000` <br>( 1.001 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `277664` <br>( 0.968 ) | `69000` <br>( 1.001 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `279928` <br>( 0.976 ) | `68996` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `283512` <br>( 0.988 ) | `68980` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `54575218.0` <br>( **Base** ) | `286832` <br>( **Base** ) | `68964` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `72413682.0` <br>( 0.8x ) | `286064` <br>( 0.997 ) | `68964` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `320528` <br>( 1.117 ) | `68996` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `311784` <br>( 1.087 ) | `69000` <br>( 1.001 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `315196` <br>( 1.099 ) | `69000` <br>( 1.001 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `316676` <br>( 1.104 ) | `69000` <br>( 1.001 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `318432` <br>( 1.11 ) | `68996` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `321104` <br>( 1.119 ) | `68980` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `32245145.0` <br>( 1.7x ) | `297056` <br>( 1.036 ) | `68964` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `297056` <br>( 1.036 ) | `68964` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `297056` <br>( 1.036 ) | `68964` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `297056` <br>( 1.036 ) | `68964` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `297056` <br>( 1.036 ) | `68964` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `297056` <br>( 1.036 ) | `68964` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `319772` <br>( 1.115 ) | `68996` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `311028` <br>( 1.084 ) | `69000` <br>( 1.001 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `314440` <br>( 1.096 ) | `69000` <br>( 1.001 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `315920` <br>( 1.101 ) | `69000` <br>( 1.001 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `317676` <br>( 1.108 ) | `68996` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `320348` <br>( 1.117 ) | `68980` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-gcc-o3-spike_rv32_min-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2789463.0` <br>( 0.6x ) | `381704` <br>( 0.973 ) | `19416` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `-` <br>( ?x ) | `385936` <br>( 0.984 ) | `19420` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `385456` <br>( 0.983 ) | `19420` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `385972` <br>( 0.984 ) | `19420` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `386396` <br>( 0.985 ) | `19420` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `386868` <br>( 0.987 ) | `19420` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `387640` <br>( 0.988 ) | `19416` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1658478.0` <br>( **Base** ) | `392156` <br>( **Base** ) | `19416` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `2738547.0` <br>( 0.6x ) | `392160` <br>( 1.0 ) | `19416` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `393504` <br>( 1.003 ) | `19420` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `392920` <br>( 1.002 ) | `19420` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `393196` <br>( 1.003 ) | `19420` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `393412` <br>( 1.003 ) | `19420` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `393644` <br>( 1.004 ) | `19420` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `394028` <br>( 1.005 ) | `19416` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `1990167.0` <br>( 0.8x ) | `397484` <br>( 1.014 ) | `19416` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `397484` <br>( 1.014 ) | `19416` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `397484` <br>( 1.014 ) | `19416` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `397484` <br>( 1.014 ) | `19416` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `397484` <br>( 1.014 ) | `19416` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `397484` <br>( 1.014 ) | `19416` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `393508` <br>( 1.003 ) | `19420` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `392924` <br>( 1.002 ) | `19420` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `393200` <br>( 1.003 ) | `19420` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `393416` <br>( 1.003 ) | `19420` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `393648` <br>( 1.004 ) | `19420` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `394032` <br>( 1.005 ) | `19416` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-gcc-o3-spike_rv32_min-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `139924419.0` <br>( 0.3x ) | `479496` <br>( 0.915 ) | `134504` <br>( 1.0 ) | 0 | TFLM | Reference | RV32IM | 0 | - |
| `-` <br>( ?x ) | `488884` <br>( 0.933 ) | `134520` <br>( 1.0 ) | 128 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `488864` <br>( 0.933 ) | `134524` <br>( 1.0 ) | 256 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `490148` <br>( 0.935 ) | `134524` <br>( 1.0 ) | 512 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `491304` <br>( 0.937 ) | `134524` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `492520` <br>( 0.94 ) | `134520` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `494636` <br>( 0.944 ) | `134504` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32IM_ZVE64X | 0 | Loop+SLP |
| `45274508.0` <br>( **Base** ) | `524068` <br>( **Base** ) | `134512` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32IM | 0 | - |
| `45620356.0` <br>( 1.0x ) | `520796` <br>( 0.994 ) | `134512` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32IM | 0 | - |
| `-` <br>( ?x ) | `548372` <br>( 1.046 ) | `134536` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `547828` <br>( 1.045 ) | `134540` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `555400` <br>( 1.06 ) | `134540` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `568340` <br>( 1.084 ) | `134540` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `598220` <br>( 1.141 ) | `134536` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `660788` <br>( 1.261 ) | `134520` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32IM_ZVE64X | 0 | Loop+SLP |
| `25528578.0` <br>( 1.8x ) | `527684` <br>( 1.007 ) | `134512` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `527684` <br>( 1.007 ) | `134512` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `527684` <br>( 1.007 ) | `134512` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `527684` <br>( 1.007 ) | `134512` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `527684` <br>( 1.007 ) | `134512` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `527684` <br>( 1.007 ) | `134512` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32IM_ZVE64X | 0 | - |
| `-` <br>( ?x ) | `545528` <br>( 1.041 ) | `134536` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `544900` <br>( 1.04 ) | `134540` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `552472` <br>( 1.054 ) | `134540` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `565412` <br>( 1.079 ) | `134540` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `595292` <br>( 1.136 ) | `134536` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |
| `-` <br>( ?x ) | `657892` <br>( 1.255 ) | `134520` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32IM_ZVE64X | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TFLM-GCC-O3-spike_rv32_min.csv) to download the raw files for this benchmark.