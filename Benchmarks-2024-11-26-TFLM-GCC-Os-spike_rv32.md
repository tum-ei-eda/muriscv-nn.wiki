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






## Results (Framework: tflm, Backend: tflmi, Toolchain: gcc, Flags: -Os, Target: spike_rv32 )



<a name="20241126-tflm-tflmi-gcc-os-spike_rv32-aww"></a>
### Audio Wake Words (`aww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `175176332.0` <br>( 0.1x ) | `134982` <br>( 0.878 ) | `36140` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `175171178.0` <br>( 0.1x ) | `135290` <br>( 0.88 ) | `36172` <br>( 1.001 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `175171178.0` <br>( 0.1x ) | `135290` <br>( 0.88 ) | `36172` <br>( 1.001 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `175171178.0` <br>( 0.1x ) | `135290` <br>( 0.88 ) | `36172` <br>( 1.001 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `175171178.0` <br>( 0.1x ) | `135290` <br>( 0.88 ) | `36172` <br>( 1.001 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `175171178.0` <br>( 0.1x ) | `135290` <br>( 0.88 ) | `36172` <br>( 1.001 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `175171178.0` <br>( 0.1x ) | `135290` <br>( 0.88 ) | `36172` <br>( 1.001 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `17307266.0` <br>( **Base** ) | `153668` <br>( **Base** ) | `36148` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `17313741.0` <br>( 1.0x ) | `153548` <br>( 0.999 ) | `36148` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `17306778.0` <br>( 1.0x ) | `154030` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17306778.0` <br>( 1.0x ) | `154030` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17306778.0` <br>( 1.0x ) | `154030` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17306778.0` <br>( 1.0x ) | `154030` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17306778.0` <br>( 1.0x ) | `154030` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17306778.0` <br>( 1.0x ) | `154030` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `4636236.0` <br>( 3.7x ) | `156278` <br>( 1.017 ) | `36148` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3296310.0` <br>( 5.3x ) | `156278` <br>( 1.017 ) | `36148` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2567596.0` <br>( 6.7x ) | `156278` <br>( 1.017 ) | `36148` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2525716.0` <br>( 6.9x ) | `156278` <br>( 1.017 ) | `36148` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2529107.0` <br>( 6.8x ) | `156278` <br>( 1.017 ) | `36148` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `2532497.0` <br>( 6.8x ) | `156278` <br>( 1.017 ) | `36148` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `17313754.0` <br>( 1.0x ) | `153908` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17313754.0` <br>( 1.0x ) | `153908` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17313754.0` <br>( 1.0x ) | `153908` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17313754.0` <br>( 1.0x ) | `153908` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17313754.0` <br>( 1.0x ) | `153908` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `17313754.0` <br>( 1.0x ) | `153908` <br>( 1.002 ) | `36180` <br>( 1.001 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-gcc-os-spike_rv32-resnet"></a>
### Image Classification (`resnet`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `746696943.0` <br>( 0.1x ) | `175586` <br>( 0.934 ) | `68904` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `746696807.0` <br>( 0.1x ) | `175834` <br>( 0.935 ) | `68936` <br>( 1.001 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `746696636.0` <br>( 0.1x ) | `175860` <br>( 0.935 ) | `68940` <br>( 1.001 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `746696636.0` <br>( 0.1x ) | `175860` <br>( 0.935 ) | `68940` <br>( 1.001 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `746696636.0` <br>( 0.1x ) | `175860` <br>( 0.935 ) | `68940` <br>( 1.001 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `746696636.0` <br>( 0.1x ) | `175860` <br>( 0.935 ) | `68940` <br>( 1.001 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `746696636.0` <br>( 0.1x ) | `175860` <br>( 0.935 ) | `68940` <br>( 1.001 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `79928051.0` <br>( **Base** ) | `188050` <br>( **Base** ) | `68896` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `79019111.0` <br>( 1.0x ) | `187804` <br>( 0.999 ) | `68896` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `79928264.0` <br>( 1.0x ) | `188566` <br>( 1.003 ) | `68928` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `79928042.0` <br>( 1.0x ) | `188370` <br>( 1.002 ) | `68932` <br>( 1.001 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `79928042.0` <br>( 1.0x ) | `188370` <br>( 1.002 ) | `68932` <br>( 1.001 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `79928042.0` <br>( 1.0x ) | `188370` <br>( 1.002 ) | `68932` <br>( 1.001 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `79928042.0` <br>( 1.0x ) | `188370` <br>( 1.002 ) | `68932` <br>( 1.001 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `79928042.0` <br>( 1.0x ) | `188370` <br>( 1.002 ) | `68932` <br>( 1.001 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `17065996.0` <br>( 4.7x ) | `191494` <br>( 1.018 ) | `68896` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `11009880.0` <br>( 7.3x ) | `191494` <br>( 1.018 ) | `68896` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `8248062.0` <br>( 9.7x ) | `191494` <br>( 1.018 ) | `68896` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `6900510.0` <br>( 11.6x ) | `191494` <br>( 1.018 ) | `68896` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5897325.0` <br>( 13.6x ) | `191494` <br>( 1.018 ) | `68896` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `5630387.0` <br>( 14.2x ) | `191494` <br>( 1.018 ) | `68896` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `79024517.0` <br>( 1.0x ) | `188320` <br>( 1.001 ) | `68928` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `79024240.0` <br>( 1.0x ) | `188124` <br>( 1.0 ) | `68932` <br>( 1.001 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `79024240.0` <br>( 1.0x ) | `188124` <br>( 1.0 ) | `68932` <br>( 1.001 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `79024240.0` <br>( 1.0x ) | `188124` <br>( 1.0 ) | `68932` <br>( 1.001 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `79024240.0` <br>( 1.0x ) | `188124` <br>( 1.0 ) | `68932` <br>( 1.001 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `79024240.0` <br>( 1.0x ) | `188124` <br>( 1.0 ) | `68932` <br>( 1.001 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-gcc-os-spike_rv32-toycar"></a>
### Anomaly Detection (`toycar`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `3119139.0` <br>( 0.6x ) | `336328` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `3119091.0` <br>( 0.6x ) | `336484` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3119091.0` <br>( 0.6x ) | `336484` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3119091.0` <br>( 0.6x ) | `336484` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3119091.0` <br>( 0.6x ) | `336484` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3119091.0` <br>( 0.6x ) | `336484` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `3119091.0` <br>( 0.6x ) | `336484` <br>( 0.987 ) | `19424` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `1839069.0` <br>( **Base** ) | `340768` <br>( **Base** ) | `19424` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `3188381.0` <br>( 0.6x ) | `340770` <br>( 1.0 ) | `19424` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `1839140.0` <br>( 1.0x ) | `341054` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1839140.0` <br>( 1.0x ) | `341054` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1839140.0` <br>( 1.0x ) | `341054` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1839140.0` <br>( 1.0x ) | `341054` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1839140.0` <br>( 1.0x ) | `341054` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1839140.0` <br>( 1.0x ) | `341054` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `1981796.0` <br>( 0.9x ) | `343088` <br>( 1.007 ) | `19424` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1854988.0` <br>( 1.0x ) | `343088` <br>( 1.007 ) | `19424` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1791584.0` <br>( 1.0x ) | `343088` <br>( 1.007 ) | `19424` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1760278.0` <br>( 1.0x ) | `343088` <br>( 1.007 ) | `19424` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1756329.0` <br>( 1.0x ) | `343088` <br>( 1.007 ) | `19424` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `1757696.0` <br>( 1.0x ) | `343088` <br>( 1.007 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `3188484.0` <br>( 0.6x ) | `341056` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3188484.0` <br>( 0.6x ) | `341056` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3188484.0` <br>( 0.6x ) | `341056` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3188484.0` <br>( 0.6x ) | `341056` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3188484.0` <br>( 0.6x ) | `341056` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `3188484.0` <br>( 0.6x ) | `341056` <br>( 1.001 ) | `19424` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |



<a name="20241126-tflm-tflmi-gcc-os-spike_rv32-vww"></a>
### Visual Wake Words (`vww`)

|  Cycles (Speedup) | Total ROM (rel.) | Total RAM (rel.) | VLEN |  Kernels    | Mode | Arch | Unroll | Auto-Vectorization |
| -----------------:|-----------------:| ----------------:| ----:|  --------- | ---- | ---- | ---- | -------------------|
| `496732695.0` <br>( 0.1x ) | `408624` <br>( 0.956 ) | `134444` <br>( 1.0 ) | 0 | TFLM | Reference | RV32GC | 0 | - |
| `496728033.0` <br>( 0.1x ) | `408932` <br>( 0.957 ) | `134476` <br>( 1.0 ) | 128 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `496728033.0` <br>( 0.1x ) | `408932` <br>( 0.957 ) | `134476` <br>( 1.0 ) | 256 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `496728033.0` <br>( 0.1x ) | `408932` <br>( 0.957 ) | `134476` <br>( 1.0 ) | 512 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `496728033.0` <br>( 0.1x ) | `408932` <br>( 0.957 ) | `134476` <br>( 1.0 ) | 1024 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `496728033.0` <br>( 0.1x ) | `408932` <br>( 0.957 ) | `134476` <br>( 1.0 ) | 2048 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `496728033.0` <br>( 0.1x ) | `408932` <br>( 0.957 ) | `134476` <br>( 1.0 ) | 4096 | TFLM | Reference | RV32GCV | 0 | Loop+SLP |
| `51813880.0` <br>( **Base** ) | `427310` <br>( **Base** ) | `134452` <br>( **Base** ) | 0 | muRISCV-NN | Scalar | RV32GC | 0 | - |
| `52777327.0` <br>( 1.0x ) | `427190` <br>( 1.0 ) | `134452` <br>( 1.0 ) | 0 | muRISCV-NN | Vector (Portable) | RV32GC | 0 | - |
| `51809659.0` <br>( 1.0x ) | `427680` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 128 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `51809659.0` <br>( 1.0x ) | `427680` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 256 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `51809659.0` <br>( 1.0x ) | `427680` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 512 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `51809659.0` <br>( 1.0x ) | `427680` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 1024 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `51809659.0` <br>( 1.0x ) | `427680` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 2048 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `51809659.0` <br>( 1.0x ) | `427680` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 4096 | muRISCV-NN | Scalar | RV32GCV | 0 | Loop+SLP |
| `15302391.0` <br>( 3.4x ) | `429920` <br>( 1.006 ) | `134452` <br>( 1.0 ) | 128 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `11783439.0` <br>( 4.4x ) | `429920` <br>( 1.006 ) | `134452` <br>( 1.0 ) | 256 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `10422267.0` <br>( 5.0x ) | `429920` <br>( 1.006 ) | `134452` <br>( 1.0 ) | 512 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9888617.0` <br>( 5.2x ) | `429920` <br>( 1.006 ) | `134452` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9841262.0` <br>( 5.3x ) | `429920` <br>( 1.006 ) | `134452` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `9844652.0` <br>( 5.3x ) | `429920` <br>( 1.006 ) | `134452` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector | RV32GCV | 0 | - |
| `52784294.0` <br>( 1.0x ) | `427558` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 128 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `52784294.0` <br>( 1.0x ) | `427558` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 256 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `52784294.0` <br>( 1.0x ) | `427558` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 512 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `52784294.0` <br>( 1.0x ) | `427558` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 1024 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `52784294.0` <br>( 1.0x ) | `427558` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 2048 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |
| `52784294.0` <br>( 1.0x ) | `427558` <br>( 1.001 ) | `134484` <br>( 1.0 ) | 4096 | muRISCV-NN | Vector (Portable) | RV32GCV | 0 | Loop+SLP |








## Original data

Click [here](Benchmarks-2024-11-26-TFLM-GCC-Os-spike_rv32.csv) to download the raw files for this benchmark.