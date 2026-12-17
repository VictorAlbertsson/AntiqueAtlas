# Antique Atlas ![Minecraft 1.16.5](https://img.shields.io/badge/minecraft-1.16.5-blue.svg) [![Build Status](https://github.com/AntiqueAtlasTeam/AntiqueAtlas/workflows/Build%20Status/badge.svg)](https://github.com/AntiqueAtlasTeam/AntiqueAtlas/actions)
Antique Atlas is a book that acts like a map featuring infinite scrolling, zoom and custom labeled markers. The map is generated around the player by calculating the average biome in each 16x16 chunk.

## About this fork

A fork of [Stereowalker's NeoForge port](https://github.com/Stereowalker/AntiqueAtlas) for Minecraft 1.21.1
(branch `1.21-neoforge`, v8.0.1), maintained for the Hardcoded modpack. Branch `hardcoded` holds these changes
on top of upstream, made in December 2026:

- Grave markers on dedicated servers: the death-marker mixin loaded on clients only.
- Opening the atlas no longer crashes the client (`/ by zero`): UnionLib 12.0.18 loads a `double` setting that has
  no range as 0, which zeroed the zoom limits. The ranges are back, with safeguards against unusable zoom settings.
- The mouse wheel zooms the map and scrolls the marker list again: since Minecraft 1.20.2 the wheel is
  `mouseScrolled`'s fourth argument, not its third.
- `build.ps1`: builds with Java 21 and copies the jar into a modpack's `mods` folder.

Changed code is marked with `Hardcoded:` comments. It builds against UnionLib 12.0.18; the atlas refuses 13.x.

Navigate the map by dragging it with the mouse, clicking arrow buttons or pressing arrow keys on the keyboard. Use the +/- keys or mouse wheel to zoom in and out.

You can export the map of the current dimension into a PNG image, see buttons on the right side of the GUI.

You can edit the configs to set which biome uses what texture, or even assign your own textures to any biome, including custom mod biomes. See tutorial on the wiki: https://github.com/Hunternif/AntiqueAtlas/wiki/Editing-Textures

### API
If you are a mod developer and you wish to interact with AntiqueAtlas, you will need the source code of the API. You can include the whole source code of AntiqueAtlas (the `...-sources.jar` in [Releases](https://github.com/Hunternif/AntiqueAtlas/releases)) which allows you to test the  interaction when debugging your mod.

Use the class `hunternif.mc.atlas.api.AtlasAPI` to obtain a reference to the API. There are 2 actual APIs: TileAPI and MarkerAPI. See javadocs/sources and the wiki for more: https://github.com/Hunternif/AntiqueAtlas/wiki/API
