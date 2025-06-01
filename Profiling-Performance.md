# How to profile performance

There are a few .NET profilers you can use. This guide will focus on using [dotTrace](https://www.jetbrains.com/profiler/) by JetBrains.

1. First follow this guide on [setting up a debug version](https://github.com/Valheim-Modding/Wiki/wiki/Debugging-Plugins-via-IDE) of valheim: https://github.com/Valheim-Modding/Wiki/wiki/Debugging-Plugins-via-IDE

2. Then follow this guide on how to [setup a Unity configuration](https://www.jetbrains.com/help/profiler/Profile_Unity_Application.html) in dotTrace.

3. Inside your dotTrace configuration, specify the path to your mods PDB files (symbol files). If these don't exist you must follow steps in [this guide](https://github.com/Valheim-Modding/Wiki/wiki/Debugging-Plugins-via-IDE) to create them.