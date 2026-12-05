# Screw-free twist lamp — STL files

A reference-inspired table lamp with a twisted base, textured shade, replaceable holder insert and twist-off bottom cover. All STL dimensions are in **millimetres**. Import at **100% scale**. Approximate assembled size: **204 mm wide × 285 mm tall**.

![Lamp colour preview: black twisted base with a soft white shade](preview/lamp_black_base.png)

Print the base and bottom cover in **black**, and the shade in **white or natural translucent filament**. STL files contain geometry; choose the filament colours in your slicer.

## Main lamp parts

| File | Print quantity | Purpose |
| --- | --- | --- |
| [01_twisted_base.stl](stl/01_twisted_base.stl) | 1 | Complete bottom/base |
| [02_textured_shade.stl](stl/02_textured_shade.stl) | 1 | Top lampshade |
| [03_carrier_E27_42p2mm.stl](stl/03_carrier_E27_42p2mm.stl) | 1 | Default E27 holder insert, 42.2 mm mounting hole |
| [04_carrier_E14_29p2mm.stl](stl/04_carrier_E14_29p2mm.stl) | Optional | E14 insert instead of E27, 29.2 mm mounting hole |
| [05_bottom_twist_cover.stl](stl/05_bottom_twist_cover.stl) | 1 | Cable-access bottom cover |

Use either the E27 or E14 insert; do not stack both. STL files do not contain filament colours. No test coupons or printer-specific G-code are included in this upload.

## Printing and assembly

See [PRINT_AND_ASSEMBLE.txt](PRINT_AND_ASSEMBLE.txt) for print orientation, support removal, clearances, purchased holder dimensions and wiring route. The complete original lamp uses printed twist fittings and the purchased socket's hand-tightened shade rings, with no separate fastening screws. Use a compatible factory-prewired insulated holder cord set with integral strain relief; printed cable guides do not replace strain relief.

The original guide recommends PETG and normal slicing with a 0.4 mm nozzle, 0.16–0.20 mm layers. The shade's central retaining lip needs local support. Exact holder dimensions and actual printer tolerances must be checked. Small/medium LED bulb envelope: up to 60 mm diameter × 110 mm long.

## Optional repair part — separate from the complete base

[Base_Upper_Section_after_L773_Z98mm.stl](recovery/Base_Upper_Section_after_L773_Z98mm.stl) contains only the **upper 35 mm** of the base, cut at **Z=98.00 mm**. It was prepared for a failed print whose Bambu preview showed layer 773 at that height. Layer numbers depend on slicing settings; this is not a universal layer-to-height conversion.

Use it only if the saved lower base is intact to 98 mm. Print this section separately on an empty bed and join the flat seam with an adhesive suitable for the actual filament. It has no snap connector at the repair seam. The repaired joint carries the holder and shade, so its strength and full cure must be checked. See [repair notes](recovery/READ_ME.txt). For a new lamp, print the **complete base** in `stl/` instead.

## Prototype status

Closed-mesh and nominal geometric-clearance checks were performed in software. Physical fit, electrical safety, operating temperatures and repair-joint strength are not certified or guaranteed. Use a low-power LED only; no incandescent or halogen bulb. The 3–5 W range in the original guide is a prototype starting range, not a validated wattage rating. Follow your filament, socket and adhesive manufacturers' limits.

`stl_manifest.json` records file sizes, triangle counts and SHA-256 checksums.
