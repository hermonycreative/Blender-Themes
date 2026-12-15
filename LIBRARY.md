# Library guide

[Theme gallery](README.md)

## One home per theme

Use a permanent lowercase slug under `themes/`, for example `themes/hermony/`. Each theme has its own README, changelog, screenshots, extension files and Blender-targeted XML downloads.

```text
themes/<theme-slug>/
  README.md
  CHANGELOG.md
  previews/
  extension/
    blender_manifest.toml
    <ThemeName>.xml
    <published-extension-package>.zip
  downloads/
    README.md
    blender-<major.minor>/
      <ThemeName>.xml
```

Create target folders only when real files are available. Additional themes follow the same layout. If a theme later has color variants, place them under `variants/<variant-slug>/`, with their own download table and target folders; do not assume that a variant is a separately approved Blender extension.

## Keep these properties separate

| Property | Example | Rule |
| --- | --- | --- |
| Theme release | `1.0.2` | Identifies the theme's design revision, independent of Blender compatibility. |
| Blender target | `5.2` | Identifies the version the XML was prepared for; use a fixed folder name. |
| Release status | `Stable` / `Preview` | A newer Blender target may remain a preview while an older target stays recommended. |
| Origin | `Original` / `Converted with ThemeMate` | Record how the file was made and the source release for conversions. |
| Testing | `Tested in Blender 4.5.x` / `Converted; not yet tested` | Conversion success is not a claim of testing in Blender. |
| Reference build | HERMONY: Blender `5.2` | Record per theme; there is no library-wide Blender version cutoff. |

Mark only one stable reference build as **Recommended**. Keep the table in each theme README authoritative; do not infer recommendation from filenames or the highest Blender version.

## Downloads and previews

- Keep paths fixed by Blender target rather than moving files into an `Older_Versions` folder.
- List stable downloads before preview builds.
- Offer standalone XML files as GitHub Release assets with an explicit `.xml` filename. Link download buttons to the exact release asset, not the raw text view, so browsers download XML without suggesting a `.txt` extension.
- Show **Converted with ThemeMate** beside every converted download and link to [ThemeMate](https://github.com/hermonycreative/ThemeMate).
- Record the source theme release, source Blender target, converter version where known, exact test version and any known differences.
- If stable and preview coexist for one target, keep the stable filename and add `_preview` to the separate test filename. Update the table when promoting a preview; do not overwrite the stable download until the preview is accepted.
- Preserve original extension metadata and package bytes when mirroring an existing published release. Any changed package needs its own release process.
- Store only actual artifacts; do not add placeholder XML or advertise unverified compatibility.

## Independent release history

Each theme has its own changelog. Future Git tags and GitHub Releases should include the theme slug, for example `hermony-v1.0.2`, so releases for different themes remain distinguishable. Use a pre-release tag such as `hermony-v1.0.3-preview.1` for an actual test release.

Attach versioned packages and XML exports to the corresponding release to preserve past downloads. Use names that identify the Blender target, for example `HERMONY_blender-4.5.xml`; include the theme release too when the source release is confirmed. Repository copies remain `HERMONY.xml` in their target folders. Batches with an unrecorded source release may use a dated conversion tag, such as `hermony-conversions-2026-12-15`, instead of assigning an unverified design version. Do not invent a new theme design version solely because the same release has been converted for another Blender target; record conversion revisions in that artifact's notes.

## Add a theme

1. Choose its permanent slug and reference Blender target.
2. Add screenshots, a short description, license details and the official Extensions URL if one exists.
3. Add the actual package and XML files; verify versions and preserve published originals.
4. Fill in the download table with target, theme version, status, origin and testing notes.
5. Add its changelog and gallery entry. Keep previews distinct from stable downloads.

## Current library

HERMONY v1.0.2 is mirrored from Blender Extensions. The package SHA-256 is `1ee5ca408595096a8b5468f2791b8d72227a526606a4ace79195782c85e97818`. The library also includes 15 HERMONY conversions supplied by the maintainer for Blender 2.80, 2.90, 3.0, 3.3–3.6, 4.0–4.5, 5.0 and 5.1. They are marked **Converted with ThemeMate**; XML validity has been checked, while target-Blender testing and the exact source/converter versions have not been recorded. No separate newer-target preview builds are included.
