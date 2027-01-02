# archr-skills

Agent skills for developing for [ArcherOS](https://arch-r.io) (formerly ArchR,
[archr-linux](https://github.com/archr-linux) on GitHub), the Arch Linux
distro for RK3326 handhelds such as the R36S and for the RK3562 AISLPC
consoles.

| Skill | What it teaches |
|---|---|
| [`archr-launcher-dev`](archr-launcher-dev/SKILL.md) | Create, test and publish themes and modules for archr-launcher (Rust + SDL2; 640×480, 720×720 and 480×320 screens): `theme.toml`, views, `[aspect.*]` layouts per screen shape, frames, sounds, `module.toml`, the JSON-RPC protocol, permissions, the sandbox, and the Theme and Module store rules. |
| [`archr-ports-dev`](archr-ports-dev/SKILL.md) | Build or adapt game ports for ArcherOS 3.3.1: where the graphics libraries live under the libmali and panfrost drivers, OpenGL ES, desktop GL and gl4es, Vulkan (libmali 1.3 for 64 and 32 bit, PanVK 1.0), OpenCL, how a port declares that it needs panfrost or libmali, the compat libraries, the read-only `/usr` and the port compatibility mode, the PortMaster launch environment, how to read an error report, and a test checklist. |
| [`archr-boot-screen-dev`](archr-boot-screen-dev/SKILL.md) | Make a boot screen, the animation the console shows while it starts: from an idea (animated SVG, recommended), a video, a GIF or pictures, light enough for the console, checked moment by moment and published in the store. |

The skills follow the [Agent Skills](https://agentskills.io) format: a folder
with a `SKILL.md` and the files it points to. Any coding assistant that reads
that format can use them.

## Install in Claude Code

Inside Claude Code:

```
/plugin marketplace add archr-linux/archr-skills
/plugin install archr@archr-skills
```

Or from a shell:

```sh
claude plugin marketplace add archr-linux/archr-skills
claude plugin install archr@archr-skills
```

Restart Claude Code. The skills load when you ask for an ArcherOS (or ArchR) theme,
module, port or boot screen, and you can also call them as
`/archr:archr-launcher-dev`, `/archr:archr-ports-dev` and
`/archr:archr-boot-screen-dev`. To update:

```sh
claude plugin marketplace update archr-skills
claude plugin update archr@archr-skills
```

## Install by hand

Copy the skill folder to your personal skills folder:

```sh
git clone https://github.com/archr-linux/archr-skills
mkdir -p ~/.claude/skills
cp -r archr-skills/archr-*-dev ~/.claude/skills/
```

For a single project, copy it to `.claude/skills/` inside that project. Other
tools that support Agent Skills read the same folder from their own skills
directory; check your tool's documentation for the path.

## What is inside

```
archr-launcher-dev/
  SKILL.md                 workflow and ground rules
  references/themes.md     theme.toml schema, limits, PC capture test, store rules
  references/modules.md    module.toml, API 1 to 4 protocol (CPU tuning, apps), permissions, sandbox, store rules
  references/checklist.md  what to verify before publishing
  assets/theme-template/   minimal theme that loads
  assets/module-template/  minimal module that passes --check-module
  scripts/precheck.py      static check of a theme or module folder (Python 3.11+)

archr-ports-dev/
  SKILL.md                 defaults and ground rules for ports
  references/libraries.md  every graphics library per GPU driver, SDL2 builds, Debian paths, compat libs
  references/graphics.md   GLES vs desktop GL, gl4es, EGL, Wayland, Mesa variables
  references/vulkan.md     loader, ICD, version, the PanVK variable, detection, fallback
  references/opencl.md     what exists on libmali, nothing on panfrost
  references/panfrost.md   declaring a panfrost requirement, detecting the driver
  references/environment.md  runemu.sh, PortMaster variables, paths, audio, input, packaging
  references/checklist.md  tests on the console and common problems

archr-boot-screen-dev/
  SKILL.md                 art formats, timing, weight, checks and publishing
```

## Limits

The skill does not replace a test on the handheld, and it cannot give a module
the "Reviewed by ArcherOS" badge: only the ArcherOS maintainer grants it after
reading the package. The references describe archr-launcher 0.21.0 with module
API 5 and theme API 3.1;
when the launcher changes, the launcher's `docs/temas.md` and `docs/modulos.md`
win.

## License

MIT. The Lucide icon in the module template is under the ISC license
(lucide-static 0.468.0).
