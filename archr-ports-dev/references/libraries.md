# Libraries on ArcherOS 3.3.1 (RK3326)

## Architecture

- `aarch64` userland in `/usr/lib`; 32-bit `armhf` in `/usr/lib32`
  (`/etc/ld.so.conf.d/arm-lib32.conf`). glibc 2.40.
- `/lib` -> `/usr/lib`. `/lib/ld-linux-aarch64.so.1`,
  `/lib/ld-linux-armhf.so.3` -> `/usr/lib32/ld-linux-armhf.so.3`.
- Library cache: `/storage/.cache/ld.so.cache` (there is no
  `/etc/ld.so.cache`). `gpudriver --start` runs `ldconfig -X` when the bound
  driver differs from the one recorded in `/storage/.cache/ld.so.cache.driver`.

## Graphics libraries per driver

| Library | Path (64 / 32) | libmali | panfrost |
|---|---|---|---|
| EGL | `/usr/lib/libEGL.so.1`, `/usr/lib32/libEGL.so.1` | `/usr/lib*/mali/libEGL.so.1` bind-mounted | libglvnd, vendor `libEGL_mesa.so.0` (`/usr/share/glvnd/egl_vendor.d/50_mesa.json`) |
| GLESv2 | `libGLESv2.so.2` | mali (mounted) | libglvnd -> Mesa |
| GLESv1 | `libGLESv1_CM.so.1` | mali (mounted) | libglvnd -> Mesa |
| GBM | `libgbm.so.1` | mali (mounted) | Mesa |
| wayland-egl | `libwayland-egl.so.1` | mali (mounted) | wayland 1.25 |
| GL (desktop) | `libGL.so.1`, `libOpenGL.so.0`, `libGLX.so.0` (libglvnd 1.7.0) | `/dev/null` mounted over `libGL.so` | Mesa |
| DRI | `/usr/lib/dri/panfrost_dri.so`, `/usr/lib32/dri/panfrost_dri.so` | unused | used |
| Vulkan loader | `/usr/lib/libvulkan.so.1`, `/usr/lib32/libvulkan.so.1` (1.4.354) | used, 64 and 32 bit | used, 64 bit |
| Vulkan ICD, libmali | `icd.d/mali.json` -> `/usr/lib/mali/libMaliVulkan.so.1`, `icd.d/mali_32.json` -> `/usr/lib32/mali/libMaliVulkan.so.1`; layer `implicit_layer.d/VkLayer_window_system_integration.json` / `_32.json` | active | `/dev/null` mounted over them |
| Vulkan ICD, PanVK | `/usr/share/vulkan/icd.d/panfrost_icd.armv8-a+crc+fp+simd.json` -> `/usr/lib/libvulkan_panfrost.so` | `/dev/null` mounted over it | active |
| libmali | `/usr/lib/libmali.so.1` and `/usr/lib32/libmali.so.1`, g29p1 (LibMali Next, from JeffyCN's mirrors) on 64 and 32 bit; kernel driver `mali_kbase` r54p3 | used | present but unusable (no `/dev/mali0`) |
| OpenCL | `/usr/lib/mali/libMaliOpenCL.so.1`, `/usr/lib32/mali/libMaliOpenCL.so.1`; ICD `/etc/OpenCL/vendors/mali.icd` | see `opencl.md` | none |

The files in `/usr/lib/mali` and `/usr/lib32/mali` are small forwarders
(`NEEDED libmali-hook.so.1`, which needs `libmali.so.1`), owned by the
`libmali` package (64-bit) and `lib32` (32-bit).

### How the mounts are made (gpudriver, `/usr/bin/gpudriver`)

libmali (`load_driver libmali`):

```sh
find /usr/{lib,lib32}/mali -type f -exec bash -c 'lib={}; mount --bind $lib ${lib/\/mali\//\/}' ';'
find /usr/{lib,lib32}/glesonly -type f -exec bash -c 'lib={}; mount --bind $lib ${lib/\/glesonly\//\/}' ';'
mount --bind /dev/null /usr/lib/libGL.so
mount --bind /dev/null /usr/lib32/libGL.so
# and /dev/null over /usr/share/vulkan/icd.d/panfrost_icd.*.json
```

A mount over a link lands on the file it points to, so `/usr/lib/libEGL.so`
(-> `libEGL.so.1` -> `libEGL.so.1.1.0`) ends up serving the mali file.
`libMaliOpenCL.so.1` has no counterpart in `/usr/lib`, so that mount fails
and OpenCL stays only in `/usr/lib/mali`.

panfrost: no mounts (it removes any left), and masks libmali's Vulkan
manifests with `/dev/null`: `icd.d/mali.json`, `icd.d/mali_32.json` and
`implicit_layer.d/VkLayer_window_system_integration*.json`.

RK3562: 64-bit libmali is g29p1 with Vulkan 1.3; 32-bit stays on g24p0
(OpenGL ES only, no `mali_32.json`), because the 32-bit g29p1 faulted in its
GLSL linker there.

pacman hooks run `archr-gpu-bind unbind|bind` and `archr-sdl-bind
unbind|bind` around transactions that touch these packages, so updates do
not fail with "Device or resource busy".

## SDL2

- Version 2.32.10. Regular build `/usr/lib/libSDL2-2.0.so.0.3200.10`
  (desktop GL + GLES + Wayland + KMSDRM + Vulkan), 32-bit
  `/usr/lib32/libSDL2-2.0.so.0.3200.10` (no Vulkan).
- GLES-only build (`-DSDL_OPENGL=OFF`): `/usr/lib/glesonly/` and
  `/usr/lib32/glesonly/`, package `SDL2_glesonly`. Mounted over the regular
  file on libmali, because PortMaster ports cannot pick a subfolder. It has
  no Vulkan support either.
- Patch `0010-forced-kmsdrm-falls-back.patch`: `SDL_VIDEODRIVER=kmsdrm` (or
  the hint) falls back to the normal order when `WAYLAND_DISPLAY` is set or
  KMSDRM fails. `ARCHR_SDL_KMSDRM=1` keeps it forced.
- SDL_image, SDL_mixer, SDL_ttf, SDL_net, SDL_gfx 2.x exist for both
  architectures (`/usr/lib32/libSDL2_*`).

## Debian multiarch paths

Created by the `archr` package (`package.mk`):

```
/usr/lib/aarch64-linux-gnu    -> .
/usr/lib/arm-linux-gnueabihf  -> ../lib32
```

Also reachable as `/lib/...`. They only redirect; a library missing from
`/usr/lib` or `/usr/lib32` is still missing.

## /usr/lib/compat

PortMaster's compat set (from `archr-linux/packages` `compat.zip`, minus
its `libcrypto.so.1.1`) plus ArcherOS packages. PortMaster's `get_controls`
sets `LD_LIBRARY_PATH=/usr/lib/compat/`; at boot `archr-compat-symlinks`
(`archr-compat-libs.service`) also links each `/usr/lib/compat/*.so*` into
`/usr/lib` when the system has no library of that soname, so runtimes that
ignore `clibs` find them. `ls /usr/lib/compat` on the console for the full
list.

| Library | Package (location) | Why |
|---|---|---|
| `libavcodec.so.58`, `libavformat.so.58`, `libavutil.so.56`, `libswscale.so.5`, `libswresample.so.3`, `libvpx.so.6`, `libwebp.so.6`, `libx264.so.155/.160`, `libx265.so.176/.192`, `libcodec2.so.0.8.1/.0.9`, `libFLAC.so.8`, `libbluray.so.2`, `libva*.so.2`, `librsvg-2.so.2`, ... | compat zip, `portmaster-compat-libs`, `compat-x264`, `compat-x265`, `compat-codec2` | Debian 11 sonames |
| `libjpeg.so.62` | `compat-libjpeg62` | classic libjpeg ABI (the system has `libjpeg.so.8`) |
| `libssl.so.1.1`, `libcrypto.so.1.1` (1.1.1w) | `openssl11` (`/usr/lib/compat`), `lib32-openssl11` (`/usr/lib32`) | Monster Hunter Tri; 32-bit `libzip.so.5` |
| `libzip.so.5` (32-bit) | `lib32-libzip` (`/usr/lib32`) | 32-bit gmloader |
| `libSDL3.so.0` (3.4.20) | `SDL3` | ports built against SDL3 (Dusklight) |
| `libphysfs.so.1` (3.2.0) | `physfs` | Solarus runtimes |
| `libfmt.so.10` (10.2.1) | `libfmt-so10` (`/usr/lib`, next to fmt 9) | PvZ Portable |
| `libtinyxml2.so.10` | `tinyxml2-so10` (`/usr/lib`) | Ship of Harkinian HD |
| `libsndio.so.7`, `libbsd.so.0`, `libmd.so.0` | `compat-sndio`, `compat-libbsd`, `compat-libmd` (`/usr/lib/compat`, linked into `/usr/lib`) | SDL2 ports built on Debian 13 or Arch |
| `libisl.so.22`, `libmpfr.so.6`, `libmpc.so.3` | `compat-libisl22`, `compat-libmpfr6`, `compat-libmpc3` (`/usr/lib/compat`, linked into `/usr/lib`) | ports that run their own gcc (Render96ex's `cc1`) |

All of them are pulled by the `portmaster` package (`PKG_DEPENDS_TARGET` for
images, `PKG_PACMAN_DEPENDS` for updating consoles). Rule: when a port needs
a library a regular Linux system has and ArcherOS lacks, the fix is a new
package like these, shipped in an update; the port is not changed.

Also installed for ports: Arch's `libluajit-5.1.so.2` (mod_ArchR.txt
preloads it for Solarus runtimes), `libjpeg.so.8` (Weston in westonwrap),
box86/box64.
