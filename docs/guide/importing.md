# Importing place and model files

Pinky's editor opens Roblox™ place files (`.rbxl`, `.rbxlx`) and model files (`.rbxm`, `.rbxmx`), binary or XML.
It reads them with pinky-port, Pinky's open-source porting tool, which runs inside the editor page. Your files
never leave your computer.

## Open a place

Either:

* choose **File > Open from File** (Ctrl+O) and pick the place file, or
* drop the place file on the editor window.

The editor holds one place at a time. If the open place has unsaved changes, it asks whether to save them first. If
you drop several place files at once, only the first one opens.

The file then goes through the four import steps below. When you finish them, the place opens as a new, unsaved
place named after the file.

## The import steps

### 1. Found

The file's name and the porting tool's report:

* how many objects, scripts and assets the file has;
* content that is built into the engine, and content that still needs a file;
* character rigs (the six-part and the fifteen-part body) and PackageLink objects;
* walk speed and jump power values set by scripts that run on the player's computer, each with a suggested limit;
* script syntax newer than Lua 5.1, which Pinky's scripts run;
* code worth a second look, such as numeric `require` calls and asset numbers written inside scripts.

The script checks are advice: they point at code to read, but they cannot prove that code is safe or will work.

### 2. Files

One row for each asset that still needs a file: its asset number, its kind, where the game uses it, and its status.

* **Images** with a numeric asset number have **Choose File...**. Pick a PNG, JPEG, GIF or BMP file. The editor
  checks it right away, with the same rules as images added in the Game Explorer, and converts GIF and BMP files to
  PNG. If the file is refused, the reason appears in its row. **Remove File** takes it back out.
* **Sounds, meshes and animations**, and addresses that are not plain numbers, can only be skipped here. Once the
  place is open, add its sounds and meshes in the Game Explorer and point the properties at them (see
  [A game's content](content.md)).
* **Skip** marks a row as left without a file, and **Undo Skip** puts it back. **Skip All Remaining** skips every
  row that has no file.

Rows you leave alone keep the status "Needs file".

### 3. Rights

Tick **I made this content or have the rights to it.** **Import** stays disabled until you do.

### 4. Report

The final report, with your choices. **Open Place** opens it. The same report is also written to the Output window.

## What you get

* Every object of a class Pinky knows, with the properties Pinky knows. An object of a class it does not know is
  left out, along with everything inside it.
* Every script's source, byte for byte. Scripts are never changed or translated.
* Each image you supplied becomes one of the game's own images, named `Images/<asset number>` in the Game Explorer.
  Every property in the place that named that asset number now names the game's image instead:
  `rbxgameasset://Images/<asset number>`.
* Asset numbers written inside scripts are not changed. The report lists them; edit the script to use the game
  image's address, or the content it needs.
* Content named by an `rbxasset://` address ships with the engine and needs no file.
* Every other asset keeps its old address and number. Pinky numbers assets in its own numbering, so an old number
  does not reach the file it named there and can name a different Pinky asset. A web address of the form
  `http://www.roblox.com/asset/?id=<number>` is read as `rbxassetid://<number>`. Sounds, meshes and animations cannot
  be carried in a game yet (see [A game's content](content.md)).

The place is kept in your browser's storage. **Save to Folder** writes it as a project folder you can keep in
version control:

```
my-game/
  place.xml     the place: every object and property
  scripts/      every script as a .lua file, in folders that follow the game's tree
  assets.tsv    every asset the game uses and its status
  assets/       the game's own images, each named by the number the game gave it (1073741824.png)
```

## Insert a model

* The **Model** button on the Model tab ("Insert a model from local files") inserts a model into Workspace.
* **Insert from File...** in the Explorer's right-click menu inserts it into the selected object when exactly one is
  selected, otherwise into Workspace.
* Dropping model files on the window inserts them into the open place, one after another. With no place open,
  they are skipped.

A `.rbxm` or `.rbxmx` model goes through the same four steps, titled **Import Model**; the last button is **Insert**.
The inserted model is selected, and the images you supplied draw on it. If a model holds a single Tool and you
insert it into Workspace, the editor asks: "Put this tool into the starter pack (otherwise drop into the 3d view)?"

The editor's own model files (`.pinkymodel`) insert directly, without the steps.

## Insert a script file

**Insert from File...** also takes script files: `.lua`, `.txt` and `.rbxs`. The editor makes a Script:

* named after the file, up to its last dot (`hello.world.lua` becomes `hello.world`);
* holding the file's text as its Source, up to 1 MiB;
* inside the selected object when exactly one is selected, otherwise in Workspace; the new Script is then
  selected.

A script's source holds one byte per character. The editor reads the file like this:

* A file that starts with a UTF-8, UTF-16 or UTF-32 byte order mark is decoded from that encoding. Any other file
  is read as Windows-1252.
* Each character becomes its Latin-1 byte. A character that has none becomes `?`.
* Windows line endings (CR LF) become plain line feeds.

Plain ASCII text comes through exactly.

---

Pinky is not affiliated with or endorsed by Roblox Corporation. Roblox™ is a trademark of Roblox Corporation.
