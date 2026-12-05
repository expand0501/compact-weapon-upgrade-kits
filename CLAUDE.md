# Compact Weapon Upgrade Kits

Version 1.0.0 sets the inventory footprint of 11 3×2 weapon kits to 2×2 through DLTX. The dedicated DDS atlas uses a proportional resize of each kit's original 150×100 crop with transparent padding. Every grid size is fixed in LTX.

The source art is provided by 3DSS for GAMMA. The kit definitions also use Boomsticks and Sharpsticks and GAMMA Immaculate Munitions Pack (GIMP) content from GAMMA. The local `G.A.M.M.A` and `v33 - going even crazier` profiles resolve the same 11 source crops with GRIP disabled and enabled respectively. The GAMMA main and dev2 manifests list the same 3DSS and GIMP archives. Expand confirmed the live build works in game on 2026-12-05. Version 1.0.0 retains the tested DDS and DLTX settings.

Packing order follows the DLTX entries. Each atlas cell is 100×100 source pixels, with 99×66 resized content before transparent padding. The 512×512 DDS stores straight RGBA without mipmaps. Keep original and modified art credits separate from any license for the patch configuration.
