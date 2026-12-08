# Earth and Moon textures

These image files are used by the 3D scenes and the Jukebox hologram.

| File | Where it is used |
|---|---|
| `earth_color_2048.jpg` | Original Earth surface texture |
| `earth_color_2048_vivid.jpg` | Brighter colour-adjusted Earth texture used in the flight scene |
| `earth_clouds_1024.png` | Transparent cloud layer above Earth in the flight scene |
| `moon_1024.jpg` | Moon surface texture in the flight scene |
| `earth_landmask_1024.png` | Land/sea mask used by the Jukebox hologram |

## Source and licensing status

The image files were copied from the `examples/textures/planets/` directory in the Three.js r160 repository. The Three.js repository is distributed under the MIT licence, but that fact alone does not establish the original creator or licence of each texture image.

The original provenance and reuse terms for these particular images have not been independently confirmed. They are not identified here as NASA imagery, and no NASA image credit is claimed.

Before reusing these images in another project, check the licence of the original image assets or replace them with images whose source and reuse terms are documented. NASA's Visible Earth catalogue is one possible source for appropriately credited Earth imagery: <https://visibleearth.nasa.gov/>.

If the images are replaced, keep the existing file names and the equirectangular layout expected by the renderer. `src/landmask.js` contains a coarse land grid derived from the current mask; update it as well if the land/sea mask changes.
