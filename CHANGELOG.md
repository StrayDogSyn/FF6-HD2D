# Release notes

## 1.0.0 · First public release

The Windows and Linux players bring HD-2D scenery to towns, dungeons, the world map and battles. Press **F1** during play to switch views. You can remap controls, adjust lighting and depth of field, and keep up to eight quick saves per ROM.

**Before playing**, read the [setup and compatibility guide](README.md). Bring your own SNES ROM. The US 1.0 release of *Final Fantasy III* has the widest support.

### A detail to watch for

The Phantom Train’s wheels make a full turn every 24 frames. During testing, the connecting rods had to stay attached in every frame while the track remained visible through the gaps. On a widescreen display, watch the far end of the train when the fight ends. It now fades out with the engine.

### Compatibility notes

- Both players require OpenGL 4.5. The Windows build has been tested under Wine on Linux. Native Windows testing is pending.
- The Linux player requires glibc 2.43 and GLIBCXX_3.4.32. Older distributions may need newer runtime libraries.
- A few full-screen battle effects still use the original picture. Some slopes in the Serpent Trench and on the mine-cart ride may look flatter than expected.
