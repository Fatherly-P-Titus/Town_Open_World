# Core sprites, version 1

Original raster artwork for the isometric town. PNG files use transparent backgrounds.

| File | Size | Anchor | Game key |
| --- | --- | --- | --- |
| bungalow_1.png | 432 x 456 | 200, 240 | bungalow |
| apartment_4.png | 432 x 676 | 200, 460 | apartment |
| tree_1.png | 191 x 425 | 96, 330 | tree |
| wooden_bench.png | 166 x 183 | 62, 100 | bench |
| sedan_1.png | 284 x 282 | 104, 140 | sedan |
| asphalt_tile.png | 128 x 64 | 64, 32 | asphalt_tile |

The anchor is the pixel position aligned to the world placement point. Asphalt is anchored at the tile center. Buildings and props use the existing footprint conventions. The renderer uses the new artwork through the PAINTED mapping in engine/asset_manager.py. The existing generated sprites remain available as fallbacks for registered objects. Moving traffic and other buildings retain their existing artwork. Road intersections retain the existing overlay.

The lighting pass recognizes the new window colors. Keep the same canvas and anchor when replacing these files.
