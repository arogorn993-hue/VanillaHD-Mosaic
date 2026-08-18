# VanillaHD Mosaic

**Free open HD labPBR resource pack for Minecraft.** Vanilla-faithful mosaic textures — not an official Mojang product.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Minecraft](https://img.shields.io/badge/Minecraft-26.2-green.svg)](#downloads)
[![labPBR](https://img.shields.io/badge/labPBR-1.3-purple.svg)](#shaders)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/arogorn993hue)

VanillaHD Mosaic is a **free, open-source** HD pack so people are not stuck behind a paywall for high-res PBR. Optional support is welcome; the pack is not gated.


![Village with Complementary labPBR](docs/ingame-villagers.jpg)

![Lakeside forest with Complementary labPBR](docs/ingame-lakeside.jpg)

![Oak log and vines with Complementary labPBR](docs/ingame-oak-log.jpg)

![Stone cliffs with Complementary labPBR](docs/ingame-cliffs.jpg)

![Vanilla 16 vs VanillaHD Mosaic](docs/compare-sheet.png)

## Downloads

Get playable zips from **[Releases](https://github.com/arogorn993-hue/VanillaHD-Mosaic/releases)** (and later CurseForge / Modrinth).

| File | What you get |
|---|---|
| **VanillaHDMosaic-256-lite-pbr.zip** | HD **blocks** + LabPBR. Everything else stays vanilla. Featured. |
| VanillaHDMosaic-256-lite.zip | 256 blocks, color only |
| VanillaHDMosaic-256-max.zip | Full 256 pack, color only |
| VanillaHDMosaic-256-max-pbr.zip | Full 256 pack + LabPBR |
| VanillaHDMosaic-512-lite.zip | 512 blocks, color only |
| VanillaHDMosaic-512-lite-pbr.zip | 512 blocks + LabPBR |
| VanillaHDMosaic-hybrid-max.zip | 512 blocks + 256 everything else, color only |
| VanillaHDMosaic-hybrid-max-pbr.zip | 512 blocks + 256 everything else + LabPBR |
| VanillaHDMosaic-512-max.zip | Full 512 pack, color only |
| VanillaHDMosaic-512-max-pbr.zip | Full 512 pack + LabPBR |

**512 max PBR** often fails to reload on 12 GB cards with Complementary — prefer **512 lite PBR** or **hybrid max PBR** for play.

- **Lite** = blocks only.
- **Max** = blocks, items, entities, GUI, etc.
- **Hybrid max** = 512 blocks + 256 everything else.

## Shaders

Works as a normal HD pack with no shader. Bump, shine, and depth need **Iris** plus a LabPBR shader. Playtested with **Complementary Reimagined**.

1. Enable VanillaHD Mosaic on top in Resource Packs.
2. Shaders: Complementary Reimagined.
3. Shader Pack Settings:

| Setting | Value |
|---|---|
| **RP Support** | **labPBR (RP Required)** — not Integrated PBR+ |
| **Generated Normals** | **OFF** (Materials → Integrated PBR) |
| **Coated Textures** | **OFF** |
| **Parallax Occlusion Mapping** | **ON** |
| **POM Depth** | **0.35** (keep this low) |
| **POM Quality** | 128 |
| **POM Distance** | 48 |
| **POM on Cutout** | Off |
| **POM Lighting Mode** | **Smooth** (not Sharp) |
| **Directional Blocklight** | Off |

If POM Depth is at the Complementary default (~0.80), 512/256 height looks like broken geometry. That is a shader setting, not a bad download.

Sharp POM lighting shades POM walls by world-facing direction. U-flipped door leaves then look like two different woods — use Smooth.

<img src="docs/shader-rp-support-labpbr.png" alt="RP Support = labPBR" width="480">

<img src="docs/shader-labpbr-materials.png" alt="POM Depth 0.35" width="480">

<img src="docs/shader-generated-normals-off.png" alt="Generated Normals off" width="480">

## Community

- **[Issues](https://github.com/arogorn993-hue/VanillaHD-Mosaic/issues)** — bugs and pack problems
- **[Releases](https://github.com/arogorn993-hue/VanillaHD-Mosaic/releases)** — zip downloads

If VanillaHD Mosaic helps you, a **star** on GitHub helps others find it — totally optional.

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Unofficial Minecraft fan project. Not affiliated with Mojang Studios or Microsoft.

## Support
**This pack includes AI-generated textures** (FLUX.2 Klein 4B, Apache-2.0). LabPBR `_n` / `_s` maps are deterministic, not a second model pass.

If VanillaHD Mosaic is useful to you, [buy me a coffee](https://buymeacoffee.com/arogorn993hue) — totally optional, but appreciated.
