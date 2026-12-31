# Pre-publish checklist

Go through the list that applies. Report each item as done, failed or "needs
the device" to the user; do not tick device items on their behalf.

## Theme

Content
- [ ] `theme.toml` at the repository root, under 64 KiB, valid TOML.
- [ ] All top-level keys come before the first `[table]` header.
- [ ] `name` with `en`, plus `pt_BR`, `es`, `ru` (also for each new view's `name`
      and for `description`).
- [ ] Positions are fractions (0..1); every `cover`, `details_*`,
      `achievements_*`, `saves_*`, `shots_grid`, `switcher_*`, `resume_*`,
      `start_widgets`, `start_area` rectangle has `x + w <= 1` and
      `y + h <= 1`, also inside `[aspect.*]` tables.
- [ ] `[aspect.*]` tables are named only `square`, `classic` or `wide`, come
      after all top-level keys, and hold no font files, `name` or sounds.
- [ ] If the theme sets `cover` or `list_width` at the top level, or moves
      the games screen, it has its own `[aspect.square]` for them (the
      default theme's square layout no longer applies).
- [ ] Every file named in `theme.toml` exists, inside the folder, with the
      exact case.
- [ ] Only store-kept file types: `toml png jpg jpeg webp svg ttf otf ogg wav
      txt md` and `LICENSE`. Sounds at most 1 MiB each.
- [ ] Converted with `archr-es2theme`: `CONVERSAO.md` read and its items
      fixed or accepted, `es`/`ru` names added, the original's license in
      `original/` allows redistribution (no NC theme without the author's
      written permission), and the credits kept (`original/` or the README).
- [ ] Fonts cover Latin accents and Cyrillic; their license allows
      redistribution (put it in the repo).
- [ ] `accent_text` is readable on `accent`, `text_secondary` on
      `background`/frames.
- [ ] Screen tables use only the words the launcher knows (`precheck.py`
      reports misspelled keys and styles); `[settings.icon_colors]` names
      only the ten pages.

PC test
- [ ] Capture test run for every view the theme defines, plus `:noart`, in
      `en,pt_BR,es,ru`, at `ARCHR_CAPTURE_SIZE` 640x480, 720x720 and 480x320 (1280x720 too when the theme targets 16:9)
      (one output folder per size); every PNG looked at (systems, games,
      games-nocover, details, dialog, Start menu, Appearance).
- [ ] User Appearance options checked over the theme: box art off (the list
      takes the whole width, no orphan `panel`), art at 55 % wide, corners 0
      and 20, Bold weight, battery percentage off, switcher background at 40 %
      and 80 % (readable over light and dark covers), text-only button hints,
      custom text and background colours (legible, `text_secondary` derived
      sensibly), and a system background (`backgrounds/<system>.png`, at screen
      size for fast loading, text readable under the curtain).
- [ ] `cargo test -p archr-ui --test resolutions` passes with the theme
      copied into the launcher's `themes/` (removed again afterwards).
- [ ] No "Unknown theme key" / "Invalid theme field" warnings for your keys.
- [ ] With 3.1 keys (shelves, screen tables, `[settings]`, `[osd]`): every
      restyled screen captured at the three sizes (themes.md, "Screens
      restyled by 3.1 keys") and looked at: shelves, Library, Favorites,
      games grid, game menu, details, Start, achievements, saves, captures,
      delete-save question, switcher, resume, search, keyboard, toast,
      Settings root, a page, Wi-Fi, a picker, and the volume OSD.
- [ ] Free screens (`el`): every screen has exactly one `list`, `carousel`
      or `grid`, plus `hints` and `status` if it should show them; no "Theme view.<id>...el[...]"
      warnings (`shipped_themes` with the theme in `themes/`); captured at
      the three sizes after the pictures loaded, with a system that has its
      own art and one that falls back, a game with and without logo,
      cover, description and rating (`rating`, `fields` lines hide when
      empty), a system with and without a `logos/` file; `when.aspect`
      elements checked on their shape.
- [ ] Carousels, wheels and grids (20261125.17): walked with ↑/↓, ←/→ and
      L1/R1 to both ends, with and without `loop`; an item with no picture
      shows its name; the focused item (scale, frame) stays inside the
      screen at 640x480 and 720x720; a capture taken mid-slide looks right;
      Animations Off changes at once; a favorite shows its badge.
- [ ] Video (20261125.18): one `video` per screen; the fallback shows
      before the clip, after it ends (`loop = false`), on a game with no
      clip and with Settings › Preview video off; the clip waits `delay`,
      stops on another item, a menu and a game launch; checked at the
      three sizes with `fit` and `radius`; no `mute = false`.
- [ ] Theme options (20261125.19): every choice of every option tried in
      Settings › Appearance (preview at once, applied on leaving, still
      there after choosing another theme and coming back; Restore defaults
      goes back to `default`); no option named like an Appearance row
      (Accent color, Background, Font...) in any language; every variable
      a choice sets also has a value in `[vars]`; with more than 3
      options, the "Theme options" page opens and lists them all.
- [ ] `include` files inside the theme folder, `.toml`, no cycle; an
      inherited view (`base`) checked at the three sizes, its `remove` ids
      really inherited, and a `name` of its own.
- [ ] Animations (20261125.20): every `enter`/`select` checked with
      Settings › Animations **On**, **Reduced** and **Off**: On slides and
      grows into place within 0.6 s (`delay` + `duration`, precheck warns);
      Reduced only fades (up to 0.12 s), no slide, grow or wait; Off
      nothing moves. Captures mid-animation look right at the three
      sizes (nothing slides from where it looks broken); `select` with
      the d-pad held changes at once; a press during the animation
      answers at once; a collection's `selected` color fades with the
      focus.
- [ ] Details screen (20261125.21), at the three sizes: a game with a
      logo and one without (the `fallback_text` name fits, no empty box);
      a description long enough to scroll: ↑/↓ move one line, the last
      line faded while there is more, not faded at the end, and short
      descriptions show no scroll arrow in the hints; with `actions`,
      L1/R1 move the lit button and A does the lit action (Play,
      Favorite, Scrape again); Y opens the game menu, B goes back; with
      `base = "games"`, nothing of the list left over (`remove`); the
      clip plays and stops like the classic preview.
- [ ] Shelves and a games grid on 720x720: nothing under the hints, no cut
      row; `[aspect.square]` adjusts hero, items and `list.h`.
- [ ] On 720x720 also: no empty gap between search results and keyboard
      (`[search] results`/`dock`), the keyboard sheet not stretched, the
      details' buttons right under the description.
- [ ] Large titles tight (`title_tracking`, about -0.02 em) and body text
      untouched; titles still fit where they wrap or shrink.
- [ ] With `[settings] title = "below"`: Wi-Fi, a page with sections and a
      picker look right at the three sizes (`ARCHR_SETTINGS_EVERY=1`).
- [ ] Hero buttons reachable (Up from the first shelf) and each does what
      it says; no `progress` key on a shelf.
- [ ] A bold face (`font_bold`) ships with the rest of its family and its
      license.
- [ ] The view a fresh install opens (`lista`) is the one you designed.
- [ ] `cargo test -p archr-ui --test shipped_themes` passes with the theme in
      `themes/`.

Device test (only the user can do these)
- [ ] Copied to `/storage/.config/archr-launcher/themes/<name>/`, selected in
      Appearance, every view checked on the real screen (and on a square or
      3:2 handheld too, if the user has one).
- [ ] Same Appearance options tried on the device (art off/wider, Bold,
      switcher background).
- [ ] Sounds, decorations and animations feel right at R36S speed.

Store
- [ ] `preview.png` 640×480 PNG ≤ 2 MB, center representative;
      optional `screenshots/1..3.png` 640×480 ≤ 2 MB.
- [ ] Public repo, topic `archr-launcher-theme`, root = theme folder.
- [ ] Optional metadata: `description` (≤ 200), `author`, `version`, `license`,
      `min_launcher` (the lowest launcher version whose features the theme
      uses, see the table in `themes.md`, or left out: it is the launcher
      package version, `0.22.2` today, not the system version v3.3.1, and
      anything higher refuses the install).
- [ ] Default branch pushed, then a release `v<version>` created (theme
      releases need no assets).
- [ ] Installed once from the store on the device and checked again.

## Module

Content
- [ ] Folder / repository root named exactly as `id` (`[a-z0-9-]{3,40}`).
- [ ] `version` x.y.z, `api_version` 1 to 4 (2 if using `config_write`,
      `hooks`, `system`, `launch`; 4 for `[app]` and `install`).
- [ ] `[run]` runtime `sh`|`bash`|`native`, entry exists, mode fits the job
      (daemon for focus events, live values, `launch.before`).
- [ ] Minimal permissions; none reserved (`write`) or unknown.
- [ ] `locales/en.toml` plus `pt_BR`, `es`, `ru`, flat, dotted keys quoted,
      same key set in all four; `name`/`description` as language tables.
- [ ] Icons downloaded from `lucide-static@0.468.0`, untouched, only those used.
- [ ] Settings rows ≤ 48, pages ≤ 8; tiles ≤ 2, shortcut ≤ 1, widget ≤ 1,
      Y item ≤ 1.
- [ ] Only protocol JSON on stdout; logs on stderr; unknown requests answered
      with `-32601`; EOF exits.

PC test
- [ ] `archr-launcher --check-module <folder>` exits 0 with no warnings.
- [ ] Every request and event the module handles piped by hand; every stdout
      line passes `jq -e .`; oneshot finishes well under 2 s.
- [ ] Behaviour with an empty or missing settings file (defaults used).

Device test (only the user can do these)
- [ ] Copied to `/storage/.config/archr-launcher/modules/<id>/`, permission
      granted, enabled; every tile, widget, Y item, page and action used.
- [ ] Still works after playing a game; `journalctl -u 'archr-mod-<id>*'`
      clean.

Store
- [ ] Public repo, topic `archr-launcher-module`, root = module folder,
      `preview.png` 640×480 committed.
- [ ] Tag `v<version>` matching the manifest, pushed.
- [ ] Release assets: `<id>-<version>.tar.gz` (from `git archive
      --prefix=<id>/`, written outside the folder), `module.toml` (same bytes
      as in the tag), `preview.png`; ≤ 8 MB packed, ≤ 16 MB unpacked,
      ≤ 500 entries.
- [ ] `gh release view v<version> --json assets -q '.assets[].name'` lists
      all three; a missing one goes up with `gh release upload` (no
      `module.toml` = "The release does not carry the module package.").
- [ ] Store opened on the device after **Refresh (Y)**: the card shows the new
      name and version, and the permissions screen opens.
- [ ] Installed once from the store on the device.
- [ ] Told the user: the "Reviewed by ArcherOS" badge is up to the maintainer
      (issue at archr-linux/archr-modules with the release link), and any new
      package needs a new review.

App (API 4, only if the module has `[app]`)
- [ ] `api_version = 4`, `mode = "daemon"`, `[app].home` set; `install` lists
      only emulated systems (never `tools`, `windows`, `setup`, `shell`,
      `moonlight`, `music`, `idtech`, `scummvm`, `j2me`) and `"ports"` only if
      it installs ports.
- [ ] First screen is placeholder-friendly: a `screen.show` goes out right
      after `initialize`/`screen.opened` (empty or cached), network results
      arrive later with `patch`; nothing blocks the first 30 s.
- [ ] Long lists: `more` plus `screen.more` for paging; covers fetched only
      for the window in `screen.visible`, not all at once.
- [ ] Pictures are PNG/JPEG/WebP under 4 MiB, relative paths inside `HOME`,
      no symlinks; `art` <= 1 MiB.
- [ ] No install without a user action: `rom.install`/`port.install` only
      inside the handling of an `action.invoke` (5 s window), on its own
      "Install" button, after the download.
- [ ] Removal sends `rom.remove`/`port.remove` and relies on the launcher's
      own question; no custom confirm in front of it.
- [ ] Quota (2 GiB, games and ports) and every error code handled with a
      readable `screen.toast`; failures leave the screen usable.
- [ ] Shutdown handled in 500 ms; no state kept only in memory.
- [ ] Looked at with the three screen sizes and with a theme other than the
      default; the carousel art `systems/app-<id>.png` is optional.
- [ ] Tested on the device: opens at once, installs, plays, removes.
