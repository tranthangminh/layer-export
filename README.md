# Layer Export, Rename & Sort

A UXP panel for Photoshop 2023 (24.0) or later that combines layer export, renaming, sorting and a few personal batch tools in one dockable panel.

## Features

- **Export:** saves each selected layer as its own file in JPG, PNG, WebP, PSD, TIFF and BMP, each with its own settings. File names are Prefix + Layer Name + Suffix. Files go to the document's folder or a folder you choose, which the panel remembers. Each layer's visibility is restored afterwards, and the whole export is a single history step. With **Smart objects at original size** on, each selected smart object is opened with Edit Contents and saved at its own size, exactly as its contents look (for example 2048×2048 inside a 1024×1024 document); other layers export as usual, and vector or camera RAW smart objects are skipped with a message.
- **Rename:** Sequence (base name, start, step, digits), Prefix / Suffix, and Find / Remove / Replace, applied to the selected layers or to every layer in the document. The preview lists exactly the layers that will be renamed.
- **Sort:** natural name sort, A → Z or Z → A, for top-level layers, all layers recursively, or the contents of one selected group.
- **Mine:**
  - *Reset an Image & Mask Subject:* four parts you can switch on or off: reset the transform and open the layer as a smart object, mask the subject, create an inverted background, then crop, save and close the contents. Without Part 1, Part 4 only runs inside smart object contents (`.psb`), so it never crops and saves your main document.
  - *Transform Layer Size:* scales the selected layers to a pixel size (Fit, Fill or Stretch), optionally centered on the canvas.
- The panel reads the current layer selection live and keeps its settings between sessions.

## Install

Extract the whole zip first, then use one of these:

- **Install.bat:** close Photoshop, then run `Install.bat`. It copies the whole `Layer Export, Rename & Sort by Max` folder to `%APPDATA%\Adobe\UXP\Plugins\External\com.max.layerxrs`. No admin rights needed.
- **By hand, when .bat files are blocked:** close Photoshop and open the `Photoshop plugin folder` shortcut. Copy the `Layer Export, Rename & Sort by Max` folder into the window that opens, then rename the copy to `com.max.layerxrs`, as Install.bat does. If the shortcut opens a different folder, `Adobe\UXP\Plugins\External` does not exist yet: create it inside `%APPDATA%` first.
- **Development:** in Adobe UXP Developer Tools, choose `Add Plugin`, pick `manifest.json` in the `Layer Export, Rename & Sort by Max` folder, then `Load`.

Open the panel from the Photoshop `Plugins` menu.

## Files

- `Layer Export, Rename & Sort by Max/`: the plugin itself.
  - `index.html`, `js/`, `css/`, `icons/`: the panel.
  - `jcx/`: the older ExtendScript dialog versions of the same tools. The panel does not use them.
- `Install.bat`: installs the plugin folder for the current Windows user.
- `Photoshop plugin folder.lnk`: opens the folder Photoshop loads this plugin from.
- In the repository only: `CHANGELOG.md`, and `_Pack plugin zip.bat`, which packs the files above into the zip people download.
