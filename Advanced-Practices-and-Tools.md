# Advanced Practices and Tools

This page contains content and links to community made tools and guides that can help you with advanced modding concepts. If you have created a guide or useful content and would like to share it with the community please add a section to this page!

## Configurations

By default BepInEx configurations files are generated with the sections in alphabetical order. One way around this can be to number your sections such as "1 - General", "2 - Advanced", etc. ComfyMods has another solution outlined in this [example](https://github.com/redseiko/ComfyMods/blob/main/EulersRuler/Extensions/ConfigFileExtensions.cs).

## Reading Unreadable Sprites and Images

Some sprites and images in the game are set to unreadable, meaning you cannot access them directly through code. [This guide](https://github.com/OrianaVenture/VentureValheim/blob/master/Icon_Overlay_101.md) shows how to render unreadable textures so you may read and use this pixel data during runtime. A use case for this would be to add overlays to existing sprites.