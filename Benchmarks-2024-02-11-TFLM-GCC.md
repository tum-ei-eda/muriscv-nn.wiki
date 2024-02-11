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

- TFLM :  a549448bb234cf3fed15ad5dabf83d06f82326ce



- Spike : 0bc176b3fca43560b9e8586cdbc41cfde073e17a
- Spike PK : 7e9b671c0415dfd7b562ac934feb9380075d4aa2



### Miscellaneous

- Used `-Os` flag for compilation.
- Benchmarks generated using [MLonMCU](https://github.com/tum-ei-eda/mlonmcu) deployment tool with minimal efforts.
- Memory metrics are reported in Bytes




## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc)


### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `174698646` (1.0x) | `132407` (1.0) | `36204` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `174698646` (1.0x) | `132407` (1.0) | `36204` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `174698646` (1.0x) | `132413` (1.0) | `36204` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `174698646` (1.0x) | `132407` (1.0) | `36204` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `174698646` (1.0x) | `132413` (1.0) | `36204` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `157549999` (1.1x) | `144774` (1.093) | `36148` (0.998) | 0 | TFLM | Reference | RV32GCP |  |
| `16644695` (10.5x) | `150798` (1.139) | `36212` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `16644695` (10.5x) | `150798` (1.139) | `36212` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `16644695` (10.5x) | `150804` (1.139) | `36212` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `16644695` (10.5x) | `150798` (1.139) | `36212` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `16644695` (10.5x) | `150804` (1.139) | `36212` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `7002129` (24.9x) | `151322` (1.143) | `36212` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `7002129` (24.9x) | `151330` (1.143) | `36212` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `2571441` (67.9x) | `151322` (1.143) | `36212` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `2571441` (67.9x) | `151330` (1.143) | `36212` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `13498251` (12.9x) | `162366` (1.226) | `36156` (0.999) | 0 | muRISCV-NN | Scalar | RV32GCP |  |
| `15939667` (11.0x) | `164764` (1.244) | `36156` (0.999) | 0 | muRISCV-NN | Packed | RV32GCP |  |


### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `745801113` (1.0x) | `172997` (1.0) | `68968` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `745801113` (1.0x) | `172997` (1.0) | `68968` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `745801113` (1.0x) | `173013` (1.0) | `68968` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `745801113` (1.0x) | `172997` (1.0) | `68968` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `745801113` (1.0x) | `173013` (1.0) | `68968` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `697912970` (1.1x) | `185266` (1.071) | `68912` (0.999) | 0 | TFLM | Reference | RV32GCP |  |
| `80995160` (9.2x) | `185298` (1.071) | `68960` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `80995160` (9.2x) | `185298` (1.071) | `68960` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `80995160` (9.2x) | `185330` (1.071) | `68960` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `80995160` (9.2x) | `185298` (1.071) | `68960` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `80995160` (9.2x) | `185330` (1.071) | `68960` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `29960342` (24.9x) | `186654` (1.079) | `68960` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `29960342` (24.9x) | `186688` (1.079) | `68960` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `8347502` (89.3x) | `186654` (1.079) | `68960` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `8347502` (89.3x) | `186688` (1.079) | `68960` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `62976509` (11.8x) | `196964` (1.139) | `68904` (0.999) | 0 | muRISCV-NN | Scalar | RV32GCP |  |
| `68431268` (10.9x) | `199958` (1.156) | `68904` (0.999) | 0 | muRISCV-NN | Packed | RV32GCP |  |


### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `3094956` (1.0x) | `333908` (1.0) | `19432` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `3094956` (1.0x) | `333908` (1.0) | `19432` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `3094956` (1.0x) | `333914` (1.0) | `19432` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `3094956` (1.0x) | `333908` (1.0) | `19432` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `3094956` (1.0x) | `333914` (1.0) | `19432` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `3097895` (1.0x) | `346264` (1.037) | `19380` (0.997) | 0 | TFLM | Reference | RV32GCP |  |
| `1969300` (1.6x) | `337546` (1.011) | `19432` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `1969300` (1.6x) | `337546` (1.011) | `19432` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `1969300` (1.6x) | `337552` (1.011) | `19432` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `1969300` (1.6x) | `337546` (1.011) | `19432` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `1969300` (1.6x) | `337552` (1.011) | `19432` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `608151` (5.1x) | `337800` (1.012) | `19432` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `608151` (5.1x) | `337806` (1.012) | `19432` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `428279` (7.2x) | `337800` (1.012) | `19432` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `428279` (7.2x) | `337806` (1.012) | `19432` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `1873278` (1.7x) | `349708` (1.047) | `19380` (0.997) | 0 | muRISCV-NN | Scalar | RV32GCP |  |
| `942627` (3.3x) | `351426` (1.052) | `19380` (0.997) | 0 | muRISCV-NN | Packed | RV32GCP |  |


### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | -------------------|
| `495266208` (1.0x) | `406111` (1.0) | `134520` (1.0) | 0 | TFLM | Reference | RV32GC |  |
| `495266208` (1.0x) | `406111` (1.0) | `134520` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `495266207` (1.0x) | `406117` (1.0) | `134520` (1.0) | 128 | TFLM | Reference | RV32GCV |  |
| `495266208` (1.0x) | `406111` (1.0) | `134520` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `495266207` (1.0x) | `406117` (1.0) | `134520` (1.0) | 1024 | TFLM | Reference | RV32GCV |  |
| `445892345` (1.1x) | `418478` (1.03) | `134464` (1.0) | 0 | TFLM | Reference | RV32GCP |  |
| `49676633` (10.0x) | `424502` (1.045) | `134528` (1.0) | 0 | muRISCV-NN | Scalar | RV32GC |  |
| `49676633` (10.0x) | `424502` (1.045) | `134528` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `49676633` (10.0x) | `424508` (1.045) | `134528` (1.0) | 128 | muRISCV-NN | Scalar | RV32GCV |  |
| `49676633` (10.0x) | `424502` (1.045) | `134528` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `49676633` (10.0x) | `424508` (1.045) | `134528` (1.0) | 1024 | muRISCV-NN | Scalar | RV32GCV |  |
| `21932927` (22.6x) | `425026` (1.047) | `134528` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `21932927` (22.6x) | `425034` (1.047) | `134528` (1.0) | 128 | muRISCV-NN | Vector | RV32GCV |  |
| `10503478` (47.2x) | `425026` (1.047) | `134528` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `10503478` (47.2x) | `425034` (1.047) | `134528` (1.0) | 1024 | muRISCV-NN | Vector | RV32GCV |  |
| `40750242` (12.2x) | `436070` (1.074) | `134472` (1.0) | 0 | muRISCV-NN | Scalar | RV32GCP |  |
| `49184061` (10.1x) | `438468` (1.08) | `134472` (1.0) | 0 | muRISCV-NN | Packed | RV32GCP |  |






## Original data

Click [here](Benchmarks-2024-02-11-TFLM-GCC.csv) to download the raw files for this benchmark.