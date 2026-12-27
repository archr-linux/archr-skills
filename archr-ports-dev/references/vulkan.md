# Vulkan on ArcherOS 3.3.1

Both GPU drivers have Vulkan on the RK3326's Mali-G31:

- **libmali** (default, LibMali Next): Arm's driver, Vulkan 1.3, 64- and
  32-bit (see [libmali](#libmali) below).
- **panfrost**: Mesa PanVK, Vulkan 1.0, 64-bit only (this section).

On the RK3562 (Mali-G52) libmali's Vulkan 1.3 is 64-bit only.

## Files (panfrost)

| | |
|---|---|
| Loader | `/usr/lib/libvulkan.so.1` -> `libvulkan.so.1.4.354` (package `vulkan-loader`) |
| ICD | `/usr/share/vulkan/icd.d/panfrost_icd.armv8-a+crc+fp+simd.json` (package `mesa`) |
| ICD library | `/usr/lib/libvulkan_panfrost.so` |
| Implicit layer | `/usr/share/vulkan/implicit_layer.d/MangoHud.aarch64.json` |
| Tools | `vulkaninfo`, `vkcube` (`vulkan-tools` 1.4.347), `vkmark` |
| 32-bit | `/usr/lib32/libvulkan.so.1`; device only under libmali (`icd.d/mali_32.json`, since update 20261218.7) |

ICD JSON on the console:

```json
{ "ICD": { "api_version": "1.4.354", "library_arch": "64",
           "library_path": "/usr/lib/libvulkan_panfrost.so" },
  "file_format_version": "1.0.1" }
```

Match it with the glob `panfrost_icd.*.json`; the middle part is the build's
CPU flags.

## Device (vulkaninfo --summary on an R36S)

```
apiVersion         = 1.0.354
driverVersion      = 26.2.7
vendorID           = 0x13b5
deviceID           = 0x70930000
deviceType         = PHYSICAL_DEVICE_TYPE_INTEGRATED_GPU
deviceName         = Mali-G31 MC1
driverID           = DRIVER_ID_MESA_PANVK
driverName         = panvk
conformanceVersion = 0.0.0.0
```

Instance version 1.4.354. Instance extensions include `VK_KHR_surface`,
`VK_KHR_wayland_surface`, `VK_KHR_display`, `VK_EXT_acquire_drm_display`,
`VK_KHR_xcb_surface`, `VK_KHR_xlib_surface`, `VK_EXT_headless_surface`,
`VK_KHR_get_physical_device_properties2`, `VK_EXT_debug_utils`.

Why 1.0: `src/panfrost/vulkan/panvk_vX_physical_device.c`,
`get_api_version()` returns 1.4 for `PAN_ARCH >= 10` and 1.0 otherwise; the
G31 is arch 7. Features gated on `PAN_ARCH >= 10` (`KHR_draw_indirect_count`,
`KHR_robustness2`, `KHR_spirv_1_4`, `EXT_conditional_rendering`, ...) are
absent. Query every extension and feature.

`MESA_VK_VERSION_OVERRIDE` (read in `src/vulkan/util/vk_util.c`) makes PanVK
report another version. The features are not there; experiments only.

## The variable

`src/panfrost/vulkan/panvk_physical_device.c`: for arch 6, 7 and 14, unless
`PAN_I_WANT_A_BROKEN_VULKAN_DRIVER` is set, device creation fails with
`VK_ERROR_INCOMPATIBLE_DRIVER` and the message
`panvk is not well-tested on v7, pass PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 ...`;
the loader then reports `Failed to detect any valid GPUs`.

ArcherOS exports it from `/etc/profile.d/041-panfrost` (source:
`projects/ArchR/packages/hardware/quirks/profile.d/041-panfrost`):

```sh
[ -d /sys/module/panfrost ] && export PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1
```

Every process started through `/etc/profile` (runemu.sh, start_*.sh, ports,
SSH login shells) has it under panfrost; under libmali it is not set. Ports
must not set it themselves.

## libmali

Since 20261202 (64-bit) and 20261218.7 (32-bit) libmali is g29p1 with ARM's
Vulkan driver: `Mali-G31`, `DRIVER_ID_ARM_PROPRIETARY`, apiVersion 1.3.303.
ICDs `icd.d/mali.json` (library_arch 64, `/usr/lib/mali/libMaliVulkan.so.1`)
and `icd.d/mali_32.json` (library_arch 32, `/usr/lib32/mali/...`). Wayland
swapchains come from the implicit layer `VK_LAYER_window_system_integration`
(`VkLayer_window_system_integration.json` / `_32.json`, package
`vulkan-wsi-layer`, built for aarch64 and armhf); `DISABLE_WSI_LAYER=1`
turns it off. Since update 20261227.1 the layer presents without blocking
the application when there is no explicit sync, so a GPU-bound program no
longer waits for each frame to finish before it goes on. The panfrost ICD is masked with `/dev/null`; under panfrost the
mali manifests are masked instead.

## Detection and fallback

Code:

1. `dlopen("libvulkan.so.1", RTLD_NOW)` or `SDL_Vulkan_LoadLibrary(NULL)`
   (only the 64-bit regular SDL2 has Vulkan; it is the active one on
   panfrost).
2. `vkCreateInstance` with `VK_KHR_surface` + `VK_KHR_wayland_surface`.
3. `vkEnumeratePhysicalDevices` count > 0.
4. Required extensions, features and formats present.

Any failure -> start the GLES renderer.

Shell:

```bash
if vulkaninfo --summary >/dev/null 2>&1; then
  RENDERER=vulkan
else
  RENDERER=gles
fi
```

`vulkaninfo` is 64-bit. Exit status measured on the R36S (panfrost): 1
without the variable, 0 with it. A 32-bit port checks in its own code.

Vulkan-only port: no panfrost requirement is needed on the RK3326 (libmali
has Vulkan 1.3); check the extensions and features on the driver it runs
on. Make it 64-bit if it must also run on the RK3562.

## Field results (R36S, panfrost, Mesa 26.2.7)

Reported working: `vkcube`, PPSSPP and RetroArch on Vulkan. `vkmark`: GPU job
faults in scenes with textures. Expect rendering faults in heavier workloads.

## Emulators

Emulators default to GLES. Settings › Games › Renderer sets
`graphics_backend` (`opengl` or `vulkan`) per system:

- RetroArch: `setsettings.sh` `set_ra_videodriver` writes
  `video_driver = vulkan` only when panfrost is loaded; under libmali, and
  for cores that run in the 32-bit RetroArch, it stays `gl` with a log line.
  The 3DS core (`azahar`) always gets `vulkan`.
- PPSSPP and Archer-3000 standalone: `GraphicsBackend = 3 (VULKAN)` when
  the GPU driver has Vulkan (PanVK, or libmali with `mali.json` and the WSI
  layer) and the SDL2 in use has Vulkan; otherwise OpenGL.
- Flycast and ArcherFly standalone: `pvr.rend = 4` under the same driver
  check; ArcherFly defaults to Vulkan when nothing is set.
- Mupen64Plus standalone (RK3326): `n64.video_plugin=rmg_parallel` loads
  the ParaLLEl-RDP Vulkan plugin with ParaLLEl-RSP (beta; falls back to
  GLideN64 without libmali's Vulkan ICD and WSI layer).

Not relevant to ports, which pick their renderer themselves.
