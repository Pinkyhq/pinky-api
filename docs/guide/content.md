# A game's content

Every image, sound, mesh and animation a game uses is named by an address in a property: `Decal.Texture`,
`ImageLabel.Image`, `Sound.SoundId`, `SpecialMesh.MeshId`, `MeshPart.MeshId`, `Animation.AnimationId` and the
like. Scripts set the same properties with the same addresses.

## Addresses

| Address | What it names |
|---|---|
| `rbxasset://<path>` | a file that ships with the engine |
| `rbxassetid://<number>` | one of Pinky's numbered assets |
| `rbxgameasset://Images/<name>` | one of the game's own images |

The numbered assets are content the engine ships, such as the default animations and interface images, numbered
in Pinky's own numbering.

## The game's own images

A game carries its own images. Open **View > Game Explorer**, then right-click **Assets**:

* **Add Image** asks for a file and a name (proposed from the file's name), then **Create**.
* **Add Multiple Images** adds several files at once, each named after its file.

Each image is named `Images/<name>`, and its address is `rbxgameasset://Images/<name>`.

* PNG, JPEG, GIF (its first frame) and BMP files are taken; the format is read from the file itself.
* A file over 32 MiB, or over 16,384 pixels on a side, is refused. An image over 1,024 pixels on a side is stored at
  the size the engine draws it. GIF and BMP files are stored as PNG. A stored image is at most 8 MiB.
* Two images cannot share a name, even with different letter case. An address matches a name exactly, letter case
  included.

To use an image, choose **Insert** in its right-click menu: it adds a Decal showing the image to the selected
object, or to Workspace when there isn't exactly one. Or type the address into a property, or set it from a script:

```lua
workspace.Sign.Decal.Texture = "rbxgameasset://Images/Logo"
```

References are by name. **Rename** asks first, because every reference to the old name stops loading; properties
and scripts are not changed. **Remove From Game** takes the name away, and references to it stop loading. Images
cannot be added, renamed or removed while a play test runs.

The images travel with the game: inside its game file, in a project folder's `assets/` (each image named by the
number the game gave it, listed in `assets.tsv`), and in the package published to Playbay.

## Sounds, meshes and animations

A game cannot carry its own sounds, meshes or animations yet. It can use the engine's built-in content
(`rbxasset://`) and Pinky's numbered assets.

## When a file is missing

A file that cannot be loaded leaves the game running:

* **Decal and Texture**: the part draws without the image.
* **Meshes**: a part whose mesh cannot load is not drawn.
* **Sounds**: the sound is silent.
* **Animations**: the track plays no poses, and Output shows `Animation failed to load, assetId:` with the asset,
  for example `asset://123` for `rbxassetid://123`.
