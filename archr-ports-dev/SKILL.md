---
name: archr-ports-dev
description: Build, adapt, package and debug game ports for ArcherOS 3.3.1 (formerly ArchR), the Arch Linux ARM distro for RK3326 handhelds such as the R36S (aarch64 + armhf lib32, Mali-G31, sway/Wayland, PortMaster preinstalled) and the RK3562 AISLPC RG43V PRO, RG52 MINI and RG43H PRO (Mali-G52). Use this skill whenever someone wants to make a port run on ArcherOS, port a game or engine to the R36S, fix a PortMaster port that fails on ArcherOS, read an ArcherOS error report of a port, choose between OpenGL ES, desktop OpenGL (gl4es), Vulkan or OpenCL there, find where libEGL/libGLESv2/libgbm/libGL/libvulkan/SDL2 live under the libmali or panfrost GPU driver, detect the active GPU driver, make a port tell the system it needs panfrost or libmali (port.json reqs opengl, panfrost.txt, libmali.txt, the launcher's switch dialog), deal with SDL_VIDEODRIVER=kmsdrm, XDG_RUNTIME_DIR=/tmp, the read-only /usr ports run with, Debian multiarch paths (/usr/lib/aarch64-linux-gnu, /usr/lib/arm-linux-gnueabihf), /usr/lib/compat sonames, the port compatibility mode (Debian runtime), gptokeyb, PortMaster control.txt / mod_ArchR.txt / libgl_ArchR.txt variables, or test a port on the console. Trigger even when the user just says "port para o ArcherOS", "port para o Arch R", "PortMaster no R36S", "jogo precisa do panfrost", "Vulkan no R36S", "relatório de erro do port" or "libmali vs panfrost".
---

# Game ports for ArcherOS

ArcherOS (the system was called ArchR / Arch R before 3.3.0; internal names
such as `archr-*`, `CFW_NAME=ArchR` and `mod_ArchR.txt` keep the old name)
runs every game inside sway (Wayland) as root. On the RK3326 the GPU is a
Mali-G31. Ports are shell scripts in `/storage/roms/ports` started by
`runemu.sh`, almost always PortMaster ports. What a port can use depends on
the **GPU driver** the user picked:

- `libmali` (default, shown as **LibMali Next**): Arm's g29p1 blob with the
  r54p3 kernel driver. OpenGL ES 1.1/2.0/3.x, EGL, GBM, OpenCL and
  **Vulkan 1.3**, for 64- and 32-bit programs. Wayland swapchains come from
  the implicit layer `VK_LAYER_window_system_integration`. No desktop GL
  (`libGL.so` is `/dev/null`).
- `panfrost` (shown as **Mesa Panfrost**): Mesa 26.2.7. OpenGL 3.1, OpenGL
  ES 3.1, Vulkan 1.0 (PanVK, 64-bit only, needs
  `PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1`, which `/etc/profile.d/041-panfrost`
  exports when `/sys/module/panfrost` exists). No OpenCL.

Both drivers keep the same file names. At boot `gpudriver --start`
bind-mounts the libmali files (and a GLES-only SDL2) over the Mesa ones, or
leaves Mesa visible; the Vulkan manifests of the driver that is not running
are masked with `/dev/null`. A port never bundles or mounts GPU libraries.

On the RK3562 consoles the same rules apply, but 32-bit programs use libmali
g24p0 (OpenGL ES only, no 32-bit Vulkan), the screen is 1024x768 or 720x1280
portrait, and the kernel is 7.3.

## Pick the right reference

| Task | Read |
|---|---|
| Which library is where, per driver; Debian paths; compat libs; SDL2 builds | `references/libraries.md` |
| OpenGL vs GLES, gl4es, EGL/Wayland/KMS, Mesa variables | `references/graphics.md` |
| Vulkan: loader, ICDs, versions, variable, detection, GLES fallback | `references/vulkan.md` |
| OpenCL on libmali, none on panfrost | `references/opencl.md` |
| Declaring that a port needs panfrost or libmali; detecting the active driver | `references/panfrost.md` |
| Launch environment, read-only `/usr`, compatibility mode, PortMaster variables, paths, audio, input, exit, packaging | `references/environment.md` |
| Testing on the console, reading an error report, common failures | `references/checklist.md` |

The public page with the same content is https://arch-r.io/docs/ports-dev/.

## Default advice

1. Target **OpenGL ES 2.0/3.0 through EGL on Wayland** (SDL2 with an ES
   profile). It runs on both drivers without asking the user anything.
2. Desktop GL only: bundle gl4es and source `libgl_ArchR.txt`, or declare
   the panfrost requirement.
3. Vulkan: both drivers have it on the RK3326 (libmali 1.3 for 64 and 32
   bit, PanVK 1.0 64-bit). Probe at runtime and fall back to GLES; check
   every extension and feature you use. A Vulkan-only port does not need
   panfrost; on the RK3562 it must be 64-bit.
4. Declare the panfrost requirement with `"reqs": ["opengl"]` in the port's
   `port.json` (PortMaster's field). The launcher then offers the switch
   instead of launching on libmali.
5. Detect the running driver with `[ -d /sys/module/panfrost ]` /
   `[ -e /dev/mali0 ]`, not with `gpudriver` (that prints the configured
   value, which can differ until reboot).
6. Read `DISPLAY_WIDTH`/`DISPLAY_HEIGHT`; never assume 640x480.
7. A library a regular Linux system has and ArcherOS lacks is a system bug,
   not a port bug: the system adds it in an update (that is how openssl 1.1,
   SDL3, physfs, fmt 10, tinyxml2 10, sndio/libbsd/libmd and
   libisl/libmpfr/libmpc got there). Tell the user to report it (the error
   report names it) instead of bundling a copy, unless the library is
   specific to the game.

## Working rules

- Use only paths, variables and behaviours that appear in the references.
  They were read from the ArcherOS sources and checked on an R36S. If the
  user asks about something they do not cover (Xwayland, OpenCL kernels
  actually running, RK3562 details not listed), say it is not confirmed
  instead of guessing.
- Never tell a port to call `gpudriver panfrost|libmali`, edit
  `/usr/share/archr/portmaster/panfrost.txt` or `libmali.txt` on the
  console, mount over system libraries, write into `/usr`, or set
  `PAN_I_WANT_A_BROKEN_VULKAN_DRIVER` itself. The first ones change system
  state and are replaced by updates; `/usr` is read-only for ports; the last
  hides that Vulkan is not supposed to be used.
- Never bundle `libEGL*`, `libGLES*`, `libgbm*`, `libGL*`, `libwayland-egl*`,
  `libvulkan*` or ICD/layer JSON files in a port.
- `SDL_VIDEODRIVER=kmsdrm` cannot get the screen under sway; ArcherOS's SDL2
  falls back to Wayland on its own. Remove the variable rather than fight it.
  Do not change `XDG_RUNTIME_DIR` either (`/tmp/wayland-1` exists only as a
  safety net since update 20261227.13).
- The driver dialogs only appear when the port is started from the
  launcher's Ports list. Scripts should still check the driver and print a
  message.
- Switching the driver needs a reboot. Do not plan tests that switch it in
  place.
- User-facing text calls the Debian runtime "port compatibility"
  ("Compatibilidade de ports"); never name another distribution for it.
- Testing on the PC proves nothing about the GPU path. Say which items still
  need a run on the handheld (`references/checklist.md`).
