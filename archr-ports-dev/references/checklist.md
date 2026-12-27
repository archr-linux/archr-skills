# Test checklist and common problems

Report each item to the user as done, failed or "needs the device". Do not
tick device items on their behalf.

## On the PC

- [ ] Binary architecture: `file <binary>` says `ARM aarch64` or
      `ARM, EABI5` (armhf, hard float).
- [ ] No GPU library bundled (`libEGL*`, `libGLES*`, `libgbm*`, `libGL*`,
      `libwayland-egl*`, `libvulkan*`, `*_icd.json`).
- [ ] Script header `# PORTMASTER: <name>.zip, <Script>.sh` in the first 10
      lines; `port.json` `name` equals `<name>.zip`.
- [ ] `attr.reqs` has `opengl` if the port cannot run on libmali.
- [ ] No `SDL_VIDEODRIVER=kmsdrm`, no hard-coded `/dev/dri/card0` output.
- [ ] Vulkan renderer (if any) has a GLES fallback; 64-bit if it must run
      on the RK3562.
- [ ] No writes into `/usr`, no `XDG_RUNTIME_DIR` change, no hard-coded
      640x480.
- [ ] Libraries a regular Linux has are not bundled "to be safe"; if the
      system lacks one, it is reported (the system adds it in an update).

## On the handheld (SSH: `ssh root@archr.local`, password `archr`)

- [ ] `cat /etc/os-release`; `gpudriver`; `ls -d /sys/module/panfrost /dev/mali0`.
- [ ] 64-bit: `ldd <binary> | grep "not found"` is empty. 32-bit: `ldd`
      prints `not a dynamic executable`; use `readelf -d <binary> | grep NEEDED`
      and check each in `/usr/lib32` and the port's `libs.armhf`.
- [ ] Started from the launcher's Ports list (not the shell), on libmali:
      runs, or shows the panfrost dialog when it should.
- [ ] Same on panfrost (switch in Settings › System › GPU driver, reboot).
- [ ] Vulkan: `vulkaninfo --summary` lists `Mali-G31` (libmali,
      `DRIVER_ID_ARM_PROPRIETARY`) or `Mali-G31 MC1` (panfrost, PanVK); the
      port picks Vulkan on both or falls back to GLES.
- [ ] Fullscreen, controls (pad and, if used, gptokeyb), sound, exit back to
      the launcher, second start keeps saves.
- [ ] `/var/log/exec.log` has no missing-library or permission errors, and
      no error report was queued (`ls /storage/.cache/error-reports/queue`).
- [ ] Exit with the port's own key; `L1 + SELECT + START` also closes it.
- [ ] Copied once from a PC over Samba (permissions lost) and still starts
      from the Ports list.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| `Permission denied` | execute bit lost in a copy | start from the Ports list (`runemu.sh` restores it) or `chmod +x` |
| `libGL.so.1: cannot open shared object file`; SDL GL context fails | libmali: `libGL.so` is `/dev/null`, SDL is the GLES-only build | GLES, gl4es + `libgl_ArchR.txt`, or `reqs: opengl` |
| `kmsdrm not available` | sway holds the display | drop `SDL_VIDEODRIVER=kmsdrm` (ArchR SDL2 falls back anyway; `ARCHR_SDL_KMSDRM=1` forces it) |
| no Vulkan GPU, `panvk is not well-tested on v7` | panfrost and the variable was unset by the port | do not touch the variable; fall back to GLES |
| no Vulkan GPU on libmali | old libmali without `mali.json` / WSI layer | update the console; fall back to GLES |
| 32-bit program finds no Vulkan device | panfrost (no 32-bit PanVK), or RK3562 (32-bit libmali g24p0) | use libmali on the RK3326, or build 64-bit |
| `wayland not available` after the port set `XDG_RUNTIME_DIR=/tmp` | console older than 20261227.13 | update; better, do not change the variable |
| `Read-only file system` writing to `/usr` | ports run with `/usr` read-only (`archr-port-ro`) | keep files in `GAMEDIR`, use `LD_LIBRARY_PATH`; `ports.protect_system=0` only as last resort |
| `GLIBC_2.41 not found`, `apt-get: command not found` | built for a Debian system | port compatibility runs it in the Debian runtime from the next start; a native build is better |
| PortMaster/SDL2 port closes on first draw on libmali | SDL2 picked desktop `opengl` renderer | leave `SDL_RENDER_DRIVER` unset (runemu sets `opengles2`) |
| `/usr/lib/arm-linux-gnueabihf/libX.so` not found | links exist, the library does not | bundle it, or check `/usr/lib/compat` |
| missing `libcrypto.so.1.1`, `libavcodec.so.58` ... | old Debian sonames | call `get_controls` (sets `LD_LIBRARY_PATH=/usr/lib/compat/`); they are also linked into `/usr/lib` |
| missing library a regular Linux has (not in `/usr/lib/compat`) | the system lacks it | report it; it is added to the system in an update |
| black screen with gl4es on panfrost | `LIBGL_FB=4` (GBM) draws nothing under sway | source `libgl_ArchR.txt` (sets 3 on panfrost) |
| window not fullscreen | `app_id` differs from the name given to `pm_platform_helper` | pass the binary path, or set `app_id` |
| crash inside libmali GLES1 | libmali bug (bzflag) | ask for the port to be added to `panfrost.txt` |
| `tasksetter: No such file or directory` | old PortMaster folder | `portmaster_prepare` restores it from the bundled release |

## Reading an error report

`runemu.sh` runs `archr-error-report port RC SECONDS OFFSET SCRIPT` after
every port (the script often exits 0 when the game failed, so the run's
output decides). With `system.error_reports` on (default) the report is
queued in `/storage/.cache/error-reports/queue/` and sent to arch-r.io
(`…/sent/` keeps the last 20; Settings › System › Error reports › See the
last report shows it). Same signature sent once; 10 a day at most.
Addresses, Wi-Fi names and account names are removed.

Sections of a port report, in order:

1. Header: `event: port`, `what:` (title), `game:` (script), `exit:` (code
   and seconds), `signature:`.
2. `failure lines`: run lines that matched a known failure pattern.
3. `port`: script, folder, `port.json` package/porter/arch/runtime/source,
   `gameinfo.xml` name, PortMaster version, `control.txt: MISSING` if so,
   `CFW_NAME`/`CFW_VERSION`/`DEVICE_NAME`/`DISPLAY_*`/`ANALOG_STICKS` as the
   port saw them, `runtime X: present|MISSING`, gptokeyb use and `.gptk`,
   `gpu:` (configured driver).
4. `missing libraries (ldd, the port's libs first)`: `ldd` on up to 20 ELF
   files (depth 3, over 1 KiB) with `LD_LIBRARY_PATH` = the file's folder,
   every folder of the port (depth 4) that holds a `.so`, `libs`, `lib`,
   `libs.<arch>`, `/usr/lib/compat`. A line here is missing from the port and
   the system: a system library to add, or a file the port forgot.
5. `script (first 80 lines)`.
6. `state`, `packages` (`archr`, `archr-launcher`), `kernel log (last 60
   lines)`.
7. `run output (exec.log, last 300 lines)`.
8. `port log <file> (last 80 lines)`: the port's own `*.log` / `log.txt`
   written during the run (or a note that the script tees it).

For a whole-console picture: `archr-report` (Settings › System ›
Diagnostics, or FN + L1 + R1 held 3 s) writes
`/storage/roms/relatorios/archr-relatorio-<date>.zip`.
