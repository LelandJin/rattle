# vulkan

Zero-dependency SPIR-V 1.0 compute shader emitter and dynamic Vulkan 1.0
compute launcher.

## Modules

| Module | What |
|---|---|
| `spirv` | Pure-Rust SPIR-V 1.0 binary emitter producing compute shaders with bounds checks (`gid < n`) for `vector_add`, `saxpy`, and `squared_relu`. |
| `runtime` | Dynamic Vulkan 1.0 loader (`vulkan-1.dll` on Windows, `libvulkan.so.1` on Linux) that allocates `HOST_VISIBLE \| HOST_COHERENT` storage buffers, builds compute pipelines from emitted SPIR-V words, dispatches on a compute queue, and reads back results. |

## From a Rattle kernel

`ptx::translate` turns the PTX that `emit_ptx` writes into a SPIR-V 1.5 compute shader for Vulkan 1.2
(`PhysicalStorageBuffer` addresses, parameters in push constants, workgroups of 64). It reads only that subset:
registers, loads and stores, integer and simple float arithmetic, comparisons and jumps. A kernel with anything
else (shared memory, atomics, 8 and 16-bit values, a thread's own arrays) is refused with the reason. The tests
give the output to `spirv-val` where it is installed. No check of this repository installs it, and Rattle's
`std` starts no program yet, so there only the words themselves are tested.

`VulkanDevice::open_for_kernels` and `run_kernel` launch such a module: a buffer argument is passed as its address.
It is `unsafe`, as nothing checks the addresses a kernel computes. A `trap` ends its thread and the launch is not
told; `emit_ptx` writes it only where control cannot get to.

A float kernel asks for subnormal numbers, infinities, NaN and the sign of zero to be kept
(`DenormPreserve`, `SignedZeroInfNanPreserve`). `run_kernel` says `Unavailable` on a device that cannot promise
it, unless `allow_unpromised_floats` was called. Both the RTX 5070 and RTX 5090 (as well as Mesa `llvmpipe`) report
`shaderSignedZeroInfNanPreserveFloat32 = 1` and `shaderDenormPreserveFloat32 = 0`; on the NVIDIA cards, two subnormals
added give 0, not their sum. The `vector_add` and `saxpy` of `src/testdata/device.ptx` have been run on:

- NVIDIA GeForce RTX 5070 (Windows): same bits as the CPU for non-subnormal numbers after `allow_unpromised_floats`.
- NVIDIA GeForce RTX 5090 (Windows 11 x86-64, driver 621.47, Vulkan 1.4.357): `n = 1000` with tail guard intact,
  0 non-subnormal mismatches, and 4 subnormal cases flushed to `+0.0` (`0x0`) on both kernels after
  `allow_unpromised_floats`.
- Mesa `llvmpipe (LLVM 22.1.2, 256 bits)` (WSL2 Ubuntu x86-64, Vulkan 1.4.354): `stack/test.sh vulkan` passes
  `the_translated_kernels_compute_what_the_cpu_does` (all 17 tests pass).

No other device and no other kernel has been run.

## Scope and limitations

- Emits SPIR-V 1.0 directly for three compute kernels; it is not yet a
  general Rattle compiler backend.
- Running the launcher requires a Vulkan 1.0 driver.
- The launcher has been run on Windows (`vulkan-1.dll`, NVIDIA GeForce RTX 5070 and RTX 5090)
  and on Linux (`libvulkan.so.1`, Mesa `llvmpipe (LLVM 22.1.2, 256 bits)` under WSL2 Ubuntu).
  Hardware NVIDIA/AMD Linux ICDs have not been tested yet.
- Its author verified the SPIR-V 1.0 shaders with Khronos `spirv-val --target-env vulkan1.0` and live execution
  on an NVIDIA GeForce RTX 5070 (Windows); the Windows RTX 5090 and Linux `llvmpipe` runs also verified
  `vector_add`, `saxpy`, and `squared_relu` (`65536` elements each). On headless CI without a Vulkan
  driver or `spirv-val`, the runtime tests return early after checking SPIR-V
  headers and instructions.
- Nothing here is proved (level A1 at best: the vendor shader compiler and
  Vulkan driver are trusted).

## Tests

```sh
stack/test.sh vulkan
```

On Windows (`stack/test.ps1` does not exist and `rattle.exe build` does not take `--tests`),
build and run the example binary directly with the packaged Windows compiler (replace `<rattle-windows>`
with the unpacked `windows-compiler` directory):

```powershell
$Names = @('core', 'os', 'access', 'heap', 'global', 'alloc', 'std')
$Libs = $Names -join ','
$Built = @($Names | ForEach-Object { "$_=<rattle-windows>\lib\$_.rti" })
& '<rattle-windows>\rattle.exe' build --unproved --baseline --target x86_64-windows `
  --library-crates $Libs --crate-name vulkan_main --output vulkan_main.exe `
  @Built "vulkan=stack\vulkan\src\lib.rt,$Libs" "vulkan_main=stack\vulkan\src\main.rt,vulkan,$Libs"
.\vulkan_main.exe
```
