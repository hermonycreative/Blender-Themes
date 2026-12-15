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
- If stable and preview coexist for one target, use separate releases and keep the XML filename unchanged in both. Mark the preview release as a pre-release and label its table row clearly. Do not overwrite the stable download until the preview is accepted.
- Preserve original extension metadata and package bytes when mirroring an existing published release. Any changed package needs its own release process.
- Store only actual artifacts; do not add placeholder XML or advertise unverified compatibility.

## Independent release history

Each theme has its own changelog. Future Git tags and GitHub Releases should include the theme slug, for example `hermony-v1.0.2`, so releases for different themes remain distinguishable. Use a pre-release tag such as `hermony-v1.0.3-preview.1` for an actual test release.

Keep the XML asset named `<ThemeName>.xml` in every release: Blender derives the installed theme name from the filename. Use a separate release for each Blender target so identical XML filenames can coexist. For HERMONY conversions with an unrecorded source release, use tags such as `hermony-blender-4.5-r1`; `r1` identifies the export revision, not a new theme design version. Once the source design revision is known, include it in the target-specific tag, for example `hermony-v1.0.3-blender-4.5-r1`.

Attach versioned extension packages to their theme release and preserve past downloads. Record the Blender target, source release where known, conversion revision and testing notes in each release. Keep only the recommended original release marked Latest; converted target releases use no release label. Actual test builds use the Pre-release label and a distinct tag. Link each download table row to the exact XML asset in its target release.

## Add a theme

1. Choose its permanent slug and reference Blender target.
2. Add screenshots, a short description, license details and the official Extensions URL if one exists.
3. Add the actual package and XML files; verify versions and preserve published originals.
4. Fill in the download table with target, theme version, status, origin and testing notes.
5. Add its changelog and gallery entry. Keep previews distinct from stable downloads.

## Current library

HERMONY v1.0.2 is mirrored from Blender Extensions. The package SHA-256 is `1ee5ca408595096a8b5468f2791b8d72227a526606a4ace79195782c85e97818`. The library also includes 15 HERMONY conversions supplied by the maintainer for Blender 2.80, 2.90, 3.0, 3.3–3.6, 4.0–4.5, 5.0 and 5.1. They are marked **Converted with ThemeMate**; XML validity has been checked, while target-Blender testing and the exact source/converter versions have not been recorded. No separate newer-target preview builds are included.
