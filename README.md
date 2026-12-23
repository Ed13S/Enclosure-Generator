> **Enclosure Generator is now part of [MakeSpec](https://github.com/Ed13S/MakeSpec).** Describe a project there and it fits a case around your real parts, with a 3D view, dimensions and STL/OBJ/GLB/OpenSCAD export. This page stays available for describing an enclosure in words.

# Enclosure: AI Case Generator

Describe the project you want to put in a case and get a 3D-printable enclosure as an OpenSCAD file (`enclosure.scad`).

**Use it online:** <https://ed13s.github.io/Enclosure-Generator/>

## How to use it
1. Get a free API key from [OpenRouter](https://openrouter.ai/keys) and paste it into the **API key** box. Optionally choose a model.
2. Write a description in **Project description**, or use **Import JSON** to bring in a spec from [MakeSpec](https://github.com/Ed13S/MakeSpec).
3. Press **Generate enclosure**, then **Copy** or download `enclosure.scad` and open it in OpenSCAD.
4. Or press **Build 3D model** to render it right in your browser (the first run downloads an OpenSCAD engine, about 11 MB). You get a rotatable preview and downloads as **STL, OBJ, GLB, glTF**, or all of them in one zip.

Import a MakeSpec `.spec` file and the description is filled in from your parts, their sizes, positions and connectors.

AI-generated dimensions can be wrong. Check them against your real parts before printing.

## Licence

All rights reserved. You may use this through the link above, or open an unmodified copy on your own device for personal use. You may not copy, modify, host or redistribute it. Suggestions are welcome: [open an issue](https://github.com/Ed13S/Enclosure-Generator/issues). Full terms in [LICENSE](LICENSE).
