# A game's content

Every image, sound, mesh and animation a game uses is named by an address in a property: `Decal.Texture`,
`ImageLabel.Image`, `Sound.SoundId`, `SpecialMesh.MeshId`, `MeshPart.MeshId`, `Animation.AnimationId` and the
like. Game scripts can read these addresses. To change a `MeshPart`'s `MeshId`, use the editor.

## Addresses

| Address | What it names |
|---|---|
| `rbxasset://<path>` or `content://<path>` | a path in the engine's built-in content |
| `rbxassetid://<number>` or `asset://<number>` | one of Pinky's numbered assets or one of the game's own files |
| `rbxgameasset://Images/<name>` | one of the game's own images |
| `rbxgameasset://Sounds/<name>` | one of the game's own sounds |

The numbered assets are content the engine ships, such as the default animations and interface images, numbered
in Pinky's own numbering. The editor assigns each of the game's own files a number from 1,073,741,824 through
2,147,483,647. A game can store up to 2,000 files. Removing a name leaves the numbered file in the game.

## The game's own images

A game carries its own images. Open **View > Game Explorer**, then right-click **Assets**:

* **Add Image** asks for a file and a name (proposed from the file's name), then **Create**.
* **Add Multiple Images** adds several files at once, each named after its file.

Each image is named `Images/<name>`, and its address is `rbxgameasset://Images/<name>`.

* PNG, JPEG, GIF (its first frame) and BMP files are taken; the format is read from the file itself.
* The editor refuses files over 32 MiB, images over 16,384 pixels on a side and images that take more than
  256 MiB to decode at four bytes per pixel. An image over 1,024 pixels on a side is stored at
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

## The game's own meshes

A game carries its own meshes as MeshParts. Right-click **Assets** in the Game Explorer and choose **Add Mesh**,
then pick an FBX or OBJ file. The editor adds a new MeshPart showing the mesh and selects it. To give a mesh to
MeshParts already in the game, select them and click the folder button in the **MeshId** row of Properties.

* A file over 32 MiB, or a mesh with more than 5,000 triangles, is refused, with the reason in a message.
* When even the mesh's shortest side is 50 studs or more, the editor offers to resize it so that side is 50 studs.
  It also asks whether to move the part to the position the file gives the mesh.
* Several meshes in one file are joined into one. Animation data is not imported, and a part keeps one texture.
  The editor tells you when it finds any of these.
* An embedded texture that passes the image checks becomes the part's `TextureID`. If it fails, the editor reports
  the problem in Output and continues importing the mesh. A texture the file only names, kept in a
  separate file, does not; the editor names it in a message.
* The part's collision shape is made from the mesh to match its `CollisionFidelity`.

The mesh appears in the Game Explorer as `Meshes/<name>`, named after its file (with a number added when the name
is taken). Its **Insert** adds another MeshPart with the same mesh, texture and size. The part's `MeshId` and
`TextureID` hold numbered addresses (`rbxassetid://<number>`) of the game's own files, so copies of the part keep
working when the name changes. Meshes cannot be added while a play test runs.

## The game's own sounds

A game carries its own sounds. Right-click **Assets** in the Game Explorer and choose **Add Sound**.
Choose an MP3 or Ogg Vorbis file, confirm or change the suggested name, then click **Create**. Each sound
is named `Sounds/<name>`, and its address is `rbxgameasset://Sounds/<name>`.

* MP3 files can use a constant or variable bitrate. Ogg files must contain a single Vorbis stream.
  The browser must be able to decode the file.
* A file over 8 MiB or longer than 7 minutes is refused, with the reason in the dialog, for example
  `Failed to create sound: The sound is longer than 7 minutes`.
* The editor stores only the audio frames of an MP3. It keeps the entire Ogg file, including its comments.
* Names follow the same rules as images' names.

**Insert** adds a Sound with its address to the selected object, or to Workspace when there isn't exactly one.
Or set a Sound's `SoundId` to the address, from Properties or a script:

```lua
workspace.Bell.Sound.SoundId = "rbxgameasset://Sounds/Chime"
```

The play button in the **Preview** row under SoundId in Properties plays it in the editor. Rename and Remove From
Game work as they do for images, and sounds cannot be added, renamed or removed while a play test runs.

Meshes and sounds travel with the game the same way images do.

## Animations

Choose **Export** in the Animation Editor to save a sequence in the game. Each export creates a new file
under `Animations/`. If the name is taken, the editor adds a number to the name. Copy the `asset://<number>`
address from Output into `Animation.AnimationId`. The game can also use built-in animations and Pinky's
numbered assets.

## When a file is missing

A file that cannot be loaded leaves the game running:

* **Decal and Texture**: the part draws without the image.
* **Meshes**: a part whose mesh cannot load is not drawn.
* **Sounds**: the sound is silent.
* **Animations**: the track plays no poses, and Output shows `Animation failed to load, assetId:` with the asset,
  for example `asset://123` for `rbxassetid://123`.
