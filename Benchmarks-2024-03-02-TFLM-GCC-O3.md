## Setup

### Simulator


- Spike ([`riscv-isa-sim `](https://github.com/riscv-software-src/riscv-isa-sim)) (ISS, CPI=1)


### Toolchains


- RISC-V GCC:
  - **Scalar:** TODO: version & url
  - **Vector:** TODO: version & url
  - **Packed:** Self compiled using patches found in https://github.com/riscv-collab/riscv-gcc/pull/258 and https://github.com/riscvarchive/riscv-binutils-gdb/pull/257



### Models


- [MLPerfTiny](https://github.com/mlcommons/tiny) Benchmark

- TODO: others!

### Package Versions

- MLonMCU : main

- TFLM :  main



- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes





## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -O3)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `53184213` <br>( 0.3x ) | `145991` <br>( 0.831 ) | `36208` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `53184213` <br>( 0.3x ) | `146023` <br>( 0.831 ) | `36208` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `53184213` <br>( 0.3x ) | `146023` <br>( 0.831 ) | `36208` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `53184213` <br>( 0.3x ) | `146023` <br>( 0.831 ) | `36208` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `53184213` <br>( 0.3x ) | `146023` <br>( 0.831 ) | `36208` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `53184213` <br>( 0.3x ) | `146023` <br>( 0.831 ) | `36208` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `53184213` <br>( 0.3x ) | `146023` <br>( 0.831 ) | `36208` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `42403197` <br>( 0.4x ) | `155544` <br>( 0.885 ) | `36168` <br>( 0.998 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `15402965` <br>( **Base** ) | `175674` <br>( **Base** ) | `36224` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `15402969` <br>( 1.0x ) | `175720` <br>( 1.0 ) | `36224` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `15402969` <br>( 1.0x ) | `175720` <br>( 1.0 ) | `36224` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `15402969` <br>( 1.0x ) | `175720` <br>( 1.0 ) | `36224` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `15402969` <br>( 1.0x ) | `175720` <br>( 1.0 ) | `36224` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `15402969` <br>( 1.0x ) | `175720` <br>( 1.0 ) | `36224` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `15402969` <br>( 1.0x ) | `175720` <br>( 1.0 ) | `36224` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `7404748` <br>( 2.1x ) | `176146` <br>( 1.003 ) | `36224` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `5219690` <br>( 3.0x ) | `176146` <br>( 1.003 ) | `36224` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `3745444` <br>( 4.1x ) | `176146` <br>( 1.003 ) | `36224` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `3707852` <br>( 4.2x ) | `176146` <br>( 1.003 ) | `36224` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `3711241` <br>( 4.2x ) | `176146` <br>( 1.003 ) | `36224` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `3714630` <br>( 4.1x ) | `176146` <br>( 1.003 ) | `36224` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `12042729` <br>( 1.3x ) | `179818` <br>( 1.024 ) | `36176` <br>( 0.999 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `5820790` <br>( 2.6x ) | `185090` <br>( 1.054 ) | `36176` <br>( 0.999 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `169763780` <br>( 0.3x ) | `193557` <br>( 0.916 ) | `68980` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `169764212` <br>( 0.3x ) | `193409` <br>( 0.915 ) | `68980` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `169764212` <br>( 0.3x ) | `193409` <br>( 0.915 ) | `68980` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `169764212` <br>( 0.3x ) | `193409` <br>( 0.915 ) | `68980` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `169764212` <br>( 0.3x ) | `193409` <br>( 0.915 ) | `68980` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `169764212` <br>( 0.3x ) | `193409` <br>( 0.915 ) | `68980` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `169764212` <br>( 0.3x ) | `193409` <br>( 0.915 ) | `68980` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `132830942` <br>( 0.4x ) | `202610` <br>( 0.959 ) | `68940` <br>( 0.999 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `54516824` <br>( **Base** ) | `211290` <br>( **Base** ) | `68980` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `54639345` <br>( 1.0x ) | `211198` <br>( 1.0 ) | `68980` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `54639345` <br>( 1.0x ) | `211198` <br>( 1.0 ) | `68980` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `54639345` <br>( 1.0x ) | `211198` <br>( 1.0 ) | `68980` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `54639345` <br>( 1.0x ) | `211198` <br>( 1.0 ) | `68980` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `54639345` <br>( 1.0x ) | `211198` <br>( 1.0 ) | `68980` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `54639345` <br>( 1.0x ) | `211198` <br>( 1.0 ) | `68980` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `28542019` <br>( 1.9x ) | `216958` <br>( 1.027 ) | `68980` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `17905943` <br>( 3.0x ) | `216958` <br>( 1.027 ) | `68980` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `13122433` <br>( 4.2x ) | `216958` <br>( 1.027 ) | `68980` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `10788705` <br>( 5.1x ) | `216958` <br>( 1.027 ) | `68980` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8759950` <br>( 6.2x ) | `216958` <br>( 1.027 ) | `68980` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `8209603` <br>( 6.6x ) | `216958` <br>( 1.027 ) | `68980` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `41647356` <br>( 1.3x ) | `218732` <br>( 1.035 ) | `68932` <br>( 0.999 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `26976131` <br>( 2.0x ) | `226386` <br>( 1.071 ) | `68932` <br>( 0.999 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `2783542` <br>( 0.6x ) | `338082` <br>( 0.988 ) | `19432` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `2783542` <br>( 0.6x ) | `338124` <br>( 0.988 ) | `19432` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2783542` <br>( 0.6x ) | `338124` <br>( 0.988 ) | `19432` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2783542` <br>( 0.6x ) | `338124` <br>( 0.988 ) | `19432` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2783542` <br>( 0.6x ) | `338124` <br>( 0.988 ) | `19432` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2783542` <br>( 0.6x ) | `338124` <br>( 0.988 ) | `19432` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2783542` <br>( 0.6x ) | `338124` <br>( 0.988 ) | `19432` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `2527586` <br>( 0.6x ) | `349666` <br>( 1.022 ) | `19380` <br>( 0.997 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `1641896` <br>( **Base** ) | `342150` <br>( **Base** ) | `19432` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `1641896` <br>( 1.0x ) | `342194` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1641896` <br>( 1.0x ) | `342194` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1641896` <br>( 1.0x ) | `342194` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1641896` <br>( 1.0x ) | `342194` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1641896` <br>( 1.0x ) | `342194` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `1641896` <br>( 1.0x ) | `342194` <br>( 1.0 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `967673` <br>( 1.7x ) | `344810` <br>( 1.008 ) | `19432` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `688241` <br>( 2.4x ) | `344810` <br>( 1.008 ) | `19432` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `548525` <br>( 3.0x ) | `344810` <br>( 1.008 ) | `19432` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `479183` <br>( 3.4x ) | `344810` <br>( 1.008 ) | `19432` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `473893` <br>( 3.5x ) | `344810` <br>( 1.008 ) | `19432` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `472878` <br>( 3.5x ) | `344810` <br>( 1.008 ) | `19432` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `1378946` <br>( 1.2x ) | `353314` <br>( 1.033 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `893494` <br>( 1.8x ) | `358470` <br>( 1.048 ) | `19380` <br>( 0.997 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `138800786` <br>( 0.3x ) | `419493` <br>( 0.934 ) | `134524` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | False | - |
| `138800831` <br>( 0.3x ) | `419525` <br>( 0.934 ) | `134524` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `138800831` <br>( 0.3x ) | `419525` <br>( 0.934 ) | `134524` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `138800831` <br>( 0.3x ) | `419525` <br>( 0.934 ) | `134524` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `138800831` <br>( 0.3x ) | `419525` <br>( 0.934 ) | `134524` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `138800831` <br>( 0.3x ) | `419525` <br>( 0.934 ) | `134524` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `138800831` <br>( 0.3x ) | `419525` <br>( 0.934 ) | `134524` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | False | Loop+SLP |
| `107265137` <br>( 0.4x ) | `429036` <br>( 0.955 ) | `134484` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GCP | False | - |
| `46335895` <br>( **Base** ) | `449176` <br>( **Base** ) | `134540` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | False | - |
| `46335891` <br>( 1.0x ) | `449222` <br>( 1.0 ) | `134540` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `46335891` <br>( 1.0x ) | `449222` <br>( 1.0 ) | `134540` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `46335891` <br>( 1.0x ) | `449222` <br>( 1.0 ) | `134540` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `46335891` <br>( 1.0x ) | `449222` <br>( 1.0 ) | `134540` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `46335891` <br>( 1.0x ) | `449222` <br>( 1.0 ) | `134540` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `46335891` <br>( 1.0x ) | `449222` <br>( 1.0 ) | `134540` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | False | Loop+SLP |
| `23575911` <br>( 2.0x ) | `449648` <br>( 1.001 ) | `134540` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | False | - |
| `17456779` <br>( 2.7x ) | `449648` <br>( 1.001 ) | `134540` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | False | - |
| `15134133` <br>( 3.1x ) | `449648` <br>( 1.001 ) | `134540` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | False | - |
| `14074920` <br>( 3.3x ) | `449648` <br>( 1.001 ) | `134540` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | False | - |
| `13990481` <br>( 3.3x ) | `449648` <br>( 1.001 ) | `134540` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | False | - |
| `13993870` <br>( 3.3x ) | `449648` <br>( 1.001 ) | `134540` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | False | - |
| `36583035` <br>( 1.3x ) | `453312` <br>( 1.009 ) | `134492` <br>( 1.0 ) | 0 | muRISCV-NN | Scalar | RV32GCP | False | - |
| `19065996` <br>( 2.4x ) | `458584` <br>( 1.021 ) | `134492` <br>( 1.0 ) | 0 | muRISCV-NN | Packed | RV32GCP | False | - |







## Original data

Click [here](Benchmarks-2024-03-02-TFLM-GCC-O3.csv) to download the raw files for this benchmark.