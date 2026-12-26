# Changelog

## 0.4.0

### Added
- Export option "Smart objects at original size": selected smart objects are saved at their own size from Edit Contents, in the enabled formats. Vector and camera RAW smart objects are skipped and listed.
- `_Pack plugin zip.bat` packs Install.bat, README.md, the shortcut and the "Layer Export, Rename & Sort by Max" plugin folder into the zip the website serves.
- `Photoshop plugin folder.lnk` opens the folder Photoshop loads the plugin from, for installing by hand on computers that block .bat files.

### Changed
- Sort is faster: each layer name is read from Photoshop once, and only layers that are out of order are moved, so sorting an already sorted document moves nothing.
- The panel's live preview pauses while Sort, Rename and the Mine tools run, so it no longer reads layers from Photoshop in the middle of a command.
- The plugin files live in the "Layer Export, Rename & Sort by Max" folder; Install.bat sits next to it and copies that whole folder.
- The website download buttons serve the zip instead of the .ccx, and the install guide covers Install.bat and the shortcut.
- Export restores every selected layer's original visibility instead of showing only the top one, and the whole export is one history step.
- The export location is remembered between sessions.
- Rename previews list the same layers the rename buttons change, including with "Rename all layers in the document".
- Transform Layer Size labels now say "Stretch" and "Center to Canvas", which is what they do.
- README describes the current tabs and the ways to install.

### Fixed
- Reset an Image & Mask Subject no longer crops and saves the main document when Part 4 runs without Part 1.
- The saved default for Rename Digits matches the panel's default (2).
- TIFF export uses the same save stage as WebP export.
- Export works on Photoshop 2023 before 24.2: instead of failing with "getEntryWithUrl is not a function", the plugin asks once for access to each export folder and remembers it. Folders picked with Change are remembered right away.
- Reset an Image & Mask Subject, Part 4 crops to the mask on Photoshop 2023 (Image > Crop through batchPlay instead of `document.selection`, which needs 25.0), and closes the smart object contents without asking to save.
- Transform Layer Size: "Center to Canvas" works on Photoshop 2023 instead of being skipped silently.

### Removed
- The .ccx package. It was older than the source; Install.bat and the shortcut install the current plugin.
- The duplicate `permissions` block in `manifest.json`.
- Unused code: the HTML fragment loader, the standalone Mine tab bootstrap, the unused `layer.svg` icon and duplicated Mine helpers.
