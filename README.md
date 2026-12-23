# VFX Studio — Godot Free Starter

![Three original procedural effects](preview.gif)

A small, ready-to-run Godot 4.8 sample project containing three transparent, animated 2D effects. Each effect includes a 512 × 512 PNG sprite sheet, 16 frames (128 × 128 px each), a Godot SpriteFrames resource, atlas metadata and recipe JSON.

| Effect | Files |
| --- | --- |
| Astral Rift | portal.png / portal.tres |
| Ember Bloom | ember.png / ember.tres |
| Verdant Aura | heal.png / heal.tres |

## Try it

1. Download **[VFX-Studio-Free-Godot-Project.zip](https://github.com/mariwechka/vfx-studio-free-starter/releases/download/v1.0.0/VFX-Studio-Free-Godot-Project.zip)** and extract it.
2. Import `project.godot` using the Godot 4.8 Project Manager, open the project and press F6/F5 to preview the showcase scene.
3. To use an effect in another project, copy `addons/vfx_studio_free` into your project's root. Create an AnimatedSprite2D, assign one of the included .tres files to its SpriteFrames property, and enable autoplay for the default animation (or call play()).

## Customize and export

[Open the free browser editor](https://vfx.mariwechka.org/editor.html) to modify the three included recipes. No account or paid credits required. The optional [VFX Studio Pro](https://vfx.mariwechka.org/) edition includes 50 editable procedural effects and ready-made game packs, sold as a one-time purchase. The paid editor and packs are not included here.

## License and provenance

The three free effects can be used in personal and commercial projects under the included [free asset license](LICENSE.txt). The effects are rendered by procedural algorithms; code and packaging were created with AI assistance. The animated preview above uses the actual exported sprite frames.


## Explore the full effect library

[Browse and play all 50 animations](https://vfx.mariwechka.org/library.html) before choosing Pro. Filter by category, loop or one-shot, and free or Pro edition. The previews are rendered from real exports; the three free recipes remain fully editable without purchase.


## Free sprite sheet quality check

Before importing an atlas, open the [Sprite Sheet Audit](https://vfx.mariwechka.org/sprite-audit.html). It works locally with your own PNG and supports a configurable grid and frame count.

- Check frame dimensions and visible bounds.
- Spot empty frames and content touching the edge of a frame.
- Estimate uncompressed RGBA texture memory and download a JSON report.

The portal sample (512 × 512, 4 × 4 grid) reports sixteen 128 × 128 frames, 1 MiB base texture memory and no boundary-contact warnings. Actual runtime FPS and texture compression depend on your engine and device.
