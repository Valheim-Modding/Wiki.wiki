<table align="center"><tr></tr><tr><td><dl>
<dt>:information_source: Note</dt><dd>

*This is **NOT** a guide for modding. It is a guide for getting started on custom asset creation for Valheim.*

This guide is based around a specific version of [AssetRipper](https://github.com/Valheim-Modding/AssetRipper/releases/tag/0.3.4.1) combined with [ExportHelper](https://github.com/heinermann/ValheimExportHelper/releases/tag/2.0.0).

**As of 24/04/2023 - Unity 2022.3.17f1 the linked version of AR and ExportHelper still works**

Using newest AR without ExportHelper requires manual changes to the project as well as broken shaders due to Unity overwriting them. 

It is therefore recommended to use the linked versions unless you don't care about shader error spam, pink shaders and such.

If you still wish to use the newest AR then you can find it [here](https://github.com/AssetRipper/AssetRipper). It's a bit different and now opens in your web browser instead. Click File -> Settings and make sure it looks like [this](https://i.imgur.com/BFJid3X.png).

</dd></dl></td></tr></table>


## Prerequisites

Download/install the following:

1. [Git](https://github.com/git-guides/install-git)
    - Choose the version for your machine. Here is a quick-link to the windows download [Install Git on Windows](https://gitforwindows.org)
    - Once Git is installed, reboot your machine and continue through this guide! Rebooting might not be needed in some cases, but it's advised to do so.
2. [AssetRipper 0.3.4.1](https://github.com/Valheim-Modding/AssetRipper/releases/tag/0.3.4.1)
    - Download *only* this version, no other version will work until ExportHelper supports AssetRipper 1.0
    - Extract it somewhere for later.
3. [ValheimExportHelper](https://github.com/heinermann/ValheimExportHelper/releases/tag/2.0.0)
    - Unpack the content of the zip into the root directory of AssetRipper (next to .exe)
    - If a window flashes when you try and open ExportHelper.exe or you don't see the Valheim logo, you can try and install .Net Runtime 6 -> 8 [.Net 6](https://dotnet.microsoft.com/en-us/download/dotnet/6.0), [.Net 7](https://dotnet.microsoft.com/en-us/download/dotnet/7.0), [.Net 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and [Git for Windows](https://gitforwindows.org/).
    - If you opt to not use the helper you will need to manually change the projectsettings and use NG Script Recovery.
4. [Unity Hub](https://unity3d.com/get-unity/download)
    - Click on **Download Unity Hub** and install it.
5. [Unity 2022.3.17f1](https://unity.com/releases/editor/whats-new/2023.2.17)
    - Click on the link in *Install this version with <ins>Unity Hub</ins>.*.
    - When installing Unity, you can uncheck all optional modules.

## Step 1: Rip Assets

1. Run <kbd>AssetRipper</kbd> by launching the ValheimExportHelper you unpacked in previous step.

2. Set *Shader Export Format* to either **Yaml Asset** or **Dummy Asset** ([See notes](#notes-about-shaders)).

![](https://i.imgur.com/WWwcBf7.png)

3. Set *Script Export Format* to either **DLL Export Without Renaming** or **Decompiled** ([See notes](#notes-about-decompiled-vs-compiled)).

![](https://i.imgur.com/9uIfvIV.png)

4. Leave all other options turned off or you wont be able to recover shaders later on.

![](https://i.imgur.com/lyftoDz.png)

5. Go to *File* ⟶ *Open Folder*. Find your Valheim directory and select the top level "Valheim" folder. (You can also drag the folder into AssetRipper). 

![](https://i.imgur.com/uGUIJua.png)

6. The AssetRipper console should contain ascii art of the Valheim logo. If not, you did not launch AssetRipper with the ValheimExportHelper.  

![](https://i.imgur.com/H0eHHwO.png)

7. Once loaded, go to *Export* ⟶ *Export all Files* and select a new empty directory (*i.e. `valheim_unity`*).  
![](https://i.imgur.com/pJi4wHn.png)

8. Wait for it to finish.

9. Find the manifest.json in Packages and add these values.
   ```
   "com.unity.inputsystem": "1.7.0",
   "com.unity.textmeshpro": "3.2.0-pre.5"
   ```

10. Delete AssetRipper in the root folder, 3rd party in Asset/ as well as the Unity.InputSystem.dll, Unity.InputSystem.ForUI.dll, & Unity.TextMeshPro.dll in Assets/Plugins.

11. Restoring shaders.
    1. Download [Yaml shaders](https://github.com/Valheim-Modding/Wiki/blob/49f3f0f1b67f68182bc6259573c037e94995623f/YamlShaders.zip).
    2. Unpack and copy the two folders Shader and Shaders to Assets/ and overwrite.

## Step 2: Open in Unity

1. Run <kbd>Unity Hub</kbd>.

2. Click on **Open**.  

   <img width="222" alt="2022-07-26 00_44_02-Unity Hub 3 2 0" src="https://user-images.githubusercontent.com/1966366/181041876-31c2640a-c496-4785-885f-532656d008d1.png">

3. Delete the folder *AssetRipper* from `valheim/Valheim <version> - <date>`.

4. Rename your export folder `valheim/Valheim <version> - <date>` to whatever you like, i.e. `ValheimRIP`.

5. Move the folder `ValheimRIP` to a permanent location. You can now delete the `valheim` folder.

6. Find and select `ValheimRIP` (or whatever you named it) and click **Open**. This will take up to 20-30 mins.

7. If the *API Update Required* message box appears, click **I Made a Backup. Go Ahead!**. (This only occur when picking Decompiled.)

      <img width="291" alt="2022-08-04 02_09_59-API Update Required" src="https://user-images.githubusercontent.com/1966366/182809760-ab72995d-27a2-4fa9-a0d9-15edf4ed6d74.png">

   If the *Do you want to enable the backends?* appears, click **Yes**.

   <img width="291" alt="2022-08-04 02_09_59-API Update Required" src="https://i.imgur.com/6qKXH5J.png">

8. Wait for the project to fully load (this can take up to 30 mins).
   1. Go to Edit -> Project Settings -> Graphics and change "Custom Shaders" to "Built-in Shader".
   2.  Open wood_portal to confirm that effects/particles looks good by playing them.

9. Perform a script recovery if needed.
    1.  Install NG Script Recovery via Package Manager from the [Unity Asset Store](https://assetstore.unity.com/packages/tools/utilities/ng-missing-script-recovery-102272)
    2.  Open NG Script Recovery from the inspector where the missing script is, or from the menu Window -> NG Tools -> NG Missing Script Recovery
    3.  In the Project tab select "Prefab", "Asset", "GameObject in Scenes"and "Scenes". Hit the Scan button.
    4.  Hit "Start Recovery" to perform an automatic recovery.
    5.  You may see a pop-up asking you to import TMP Essentials. Click "Import TMP Essentials" and close the pop-up.
    6.  Finish the script recovery by manually picking the best match for any remaining broken object until the process is finished.
    7.  If you care about scenes with displaying font then you will need to repeat this process for all scenes (Start, Loading, Main. After you're done open them and search for "Text" and you will see that the font is missing. Select all Text in bulk and then select the font "LiberationSans SDF".

10. You should now have a good rip you can work on. There will still be a few missing materials, scripts in scenes. These are not urgent to fix but you can if you want. For convenience you can put all missing materials to Standard (all fog, mist, smoke, dust uses Lux Lit Bumped). For fonts you can use any of the TMP ones the included working Valheim-AveriaSerifLibre, Valheim-Norsebold (Averia for main menu text, NorseBold for main menu start, settings, credits, exit as well as in game text). This step is only useful if you care about exploring scenes with working shaders, text and if you don't you can ignore this.
    
11. [Optional] Create a copy of your `ValheimRIP` folder in the same directory. Rename the copy to something like `ValheimRIPCustom`. Your `ValheimRIP` folder will be used as a clean version of the ripped game assets and the `ValheimRIPCustom` version is where you will duplicate, create new, or edit existing assets. 

If you need further help you can join any of the modding Discords linked [here](https://github.com/Valheim-Modding/Wiki/wiki/Modding-Discords). 

🥳 That's it. Happy modding! Keep reading for more information.

### Notes about Shaders 

- Dummy shaders are editable and can be used with Shader Replacer but effects/particles looks broken in Unity.

- Yaml shaders are not editable but effects/particles looks correct in Unity (you will need to recover them first).

### What do I pick?

- Pick Dummy if you want to use Valheims shaders with Shader Replacer and you do not care about effects/particles that looks broken (white/pink squares or other artifact looking graphics)

- Pick Yaml if you want to have effects/particles that look correct and that you can use as reference when replacing them with standard, legacy, custom.

### Notes about Decompiled vs Compiled.

- Use Decompile if you want to be able to have all the DLLs in a decompiled form and easy access to .cs files.
Using this option will result in compiler errors that will need to be fixed.

- Use DLL Export Without Renaming if you want all your DLLs in a compiled form and don't need easy access to all scripts.
Using this option will not result in compiler errors.

### Notes on Setting up Graphics APIs

If you are creating assets for the game you will want to make sure your build is compatible with Vulkan and OpenGL graphics. If you do not do this for your project then some items in the game *will* show up incorrectly, typically untextured bright pink/magenta, for some players and there will be related errors in Player.log.

1. Open your unity development project.
2. Go to Edit -> Project Settings.
3. In the Player tab find the "Other settings".
   1. Uncheck "Auto Graphics API for Windows".
   2. Under "Graphics APIs for Windows" make sure both "Direct3D11" and "Vulkan" are added.
   3. Uncheck "Auto Graphics API for Linux".
   4. Under "Graphics APIs for Linux" make sure both "OpenGLCore" and "Vulkan" are added.

Error message example, showing missing OpenGL support:
```
Desired shader compiler platform 15 is not available in shader blob
ERROR: Shader Unlit/Color shader is not supported on this GPU (none of subshaders/fallbacks are suitable)
```

### Notes on Current Issues

#### Common Errors
These common error logs can be ignored for now.

> Destroy may not be called from edit mode! Use DestroyImmediate instead.  
Destroying an object in edit mode destroys it permanently.

> Assertion failed on expression: 'CurrentThreadIsMainThread()'

#### Common Issues
- Mouse does not get locked to the playtest window.
- Some UI elements like the stamina bar don't disappear or will flash.

<details><summary>

## Game Versions 0.214.3 - 0.217.25
</summary>

Use these versions when ripping the older game version:

* [AssetRipper 0.3.0.0](https://github.com/AssetRipper/AssetRipper/releases/tag/0.3.0.0)
    - This version **is** a December pre-release, not the latest version.
    - Under *Assets*, download <code>AssetRipperGUI_<kbd>Your Operating System</kbd>.zip</code>.
    - Extract it somewhere for later.
* [ValheimExportHelper 1.5.0](https://github.com/heinermann/ValheimExportHelper/releases/tag/1.5.0)
    - Under *Assets*, download <code>ValheimExportHelper.zip</code>.
    - Extract all (4) files to the `AssetRipper/Plugins` directory (create a `Plugins` folder if it is missing).
* [Unity 2020.3.45](https://unity.com/releases/editor/whats-new/2020.3.45)
    - Click on the link in *Install this version with <ins>Unity Hub</ins>.*.
    - When installing Unity, you can uncheck all optional modules.

</details>

<details><summary>

## Old Guides 2022
</summary>

## Installing Asset Bundle Browser
The purpose of the [Unity Asset Bundle Browser tool](https://github.com/Unity-Technologies/AssetBundles-Browser) is to export your modded prefabs into a standalone asset bundle.

1. Go to *Window* ⟶ *Package Manager*.  
   <img width="133" alt="2022-07-28 00_04_28-" src="https://user-images.githubusercontent.com/1966366/181443680-31277693-00ff-47a5-82ff-46aee7ff8570.png">
2. Click on the **➕▼** button and choose *Add package from git URL*.  
   <img width="170" alt="2022-07-28 00_04_56-Package Manager" src="https://user-images.githubusercontent.com/1966366/181443700-896d9e89-a09a-47b3-b31d-fab1ee0f68a4.png">
3. Paste `https://github.com/Unity-Technologies/AssetBundles-Browser.git` and click **Add**.  
   <img width="228" alt="2022-07-28 00_05_15-Package Manager" src="https://user-images.githubusercontent.com/1966366/181443714-0cde7934-95a6-4729-ab65-4f2b3ff5a857.png">


### Unity Project for Valheim Asset Development


<table align="center"><tr></tr><tr><td><dl>
<dt>:information_source: Note</dt><dd>

*This is a minimalistic tutorial for achieving asset creation in Valheim. It will **not** allow scene browsing or play testing.*

*If you want more, follow [the advanced tutorial](#advanced-ripping-assets-for-valheim-data-mining-and-scene-viewing).*
</dd></dl></td></tr></table>

#### Step 1: Rip Assets
1. Run <kbd>AssetRipper</kbd>.
2. Set *Script Export Format* to **Dll Export Without Renaming**.  
   <img width="316" alt="2022-07-26 08_01_33-Asset Ripper GUI" src="https://user-images.githubusercontent.com/1966366/181040958-847ee80b-9dd1-4c44-8342-98d777b5fca2.png">

3. Go to *File* ⟶ *Open Folder* and find your Valheim directory.  
   <img width="104" alt="2022-07-21 19_15_02-Asset Ripper GUI" src="https://user-images.githubusercontent.com/1966366/181041230-f1747136-079a-40ac-9441-986e9eb99c81.png">

4. Once loaded, go to *Export* ⟶ *Export all Files* and select a new empty directory (*i.e. `valheim_unity`*).  
   <img width="203" alt="2022-07-21 19_16_21-Asset Ripper GUI" src="https://user-images.githubusercontent.com/1966366/181041370-c204a515-bb1c-4464-bab3-2c82e826abf4.png">

5. Wait for it to finish.

#### Step 2: Open in Unity
1. Run <kbd>Unity Hub</kbd>.
2. Click on **Open**.  
   <img width="222" alt="2022-07-26 00_44_02-Unity Hub 3 2 0" src="https://user-images.githubusercontent.com/1966366/181041876-31c2640a-c496-4785-885f-532656d008d1.png">

3. Find and select `valheim_unity/valheim/ExportedProject` and click **Open**.
4. If the *API Update Required* message box appears, click **I Made a Backup. Go Ahead!**.
5. <details><summary>If the <i>Enter Safe Mode?</i> message box appears... <i>(click for more)</i></summary>
   <img width="294" alt="2022-07-26 01_45_50-Enter Safe Mode_" src="https://user-images.githubusercontent.com/1966366/181042065-0e7e456d-c15e-4bf7-9980-324d68bd69d4.png">
   
   1. Click **Enter Safe Mode**.
   2. If you see two error messages involving `Library\PackageCache\com.unity.collab-proxy`...  
      <img width="379" alt="2022-07-26 01_53_20-ExportedProject - SAFE MODE - 2020 3 33f1 _DX11_" src="https://user-images.githubusercontent.com/1966366/181042284-dd92e215-9b3c-47db-9775-6d6d16657830.png">

      1. Go to *Window* ⟶ *Package Manager*.  
         <img width="144" alt="2022-07-26 15_43_48-ExportedProject - SAFE MODE - 2020 3 30f1 _DX11_" src="https://user-images.githubusercontent.com/1966366/181164407-b1526918-6a92-40b4-8e20-f6e5a9afab03.png">

      2. Click on the *Packages* dropdown and choose **In Project**.  
         <img width="149" alt="2022-07-26 01_57_39-Package Manager" src="https://user-images.githubusercontent.com/1966366/181042659-92071acf-bb79-4fb9-97cd-e0dcec96ecb5.png">

      3. Select *Version Control* from the list and click **Remove**.  
         <img width="603" alt="2022-07-26 08_10_04-Package Manager" src="https://user-images.githubusercontent.com/1966366/181042893-838bfee6-5412-4021-96cb-c1364bda2b79.png">

   3. If you have other problems, consult the [Discord](#discord).
   </details>
6. Wait until the project is fully loaded.

#### Step 3: Compatibility Fixes
These changes are to fix compatibility issues with exported assets in Valheim.

1. Click *Edit* ⟶ *Project Settings...*  
   <img width="149" alt="2022-07-26 01_54_39-" src="https://user-images.githubusercontent.com/1966366/181043968-5cc645b7-e595-4650-b42d-e8f208c6297d.png">

    1. Under *Player* ⟶ *Other Settings* ⟶ *Rendering*...
       1. Uncheck *Auto Graphics API for Windows*
       1. Uncheck *Auto Graphics API for Linux*
       1. Click the **➕** under *Graphics APIs for Windows* and choose **Vulkan** to add it to the list.  
          <img width="584" alt="2022-07-26 21_58_48-AssetBundle - SampleScene - PC, Mac   Linux Standalone - Unity 2020 3 33f1 Perso" src="https://user-images.githubusercontent.com/1966366/181167005-c1ef0904-84d3-47b5-8dd6-e8af7e76c7d1.png">  
          <img width="127" alt="2022-07-26 21_47_01-Project Settings" src="https://user-images.githubusercontent.com/1966366/181163780-42a6f8a2-35b6-480f-ae0c-263a462b2e80.png">
    1. Under *Graphics* ⟶ *Built-in Shader Settings*, change the *Deferred* option from ~~**Custom shader**~~ to **Built-in shader**.  
       <img width="313" alt="2022-07-26 08_17_30-Project Settings" src="https://user-images.githubusercontent.com/1966366/181044905-1e140548-6e22-4ef5-b8b9-cfe48d42c3ca.png">



### (Advanced) Ripping Assets for Valheim Data Mining and Scene Viewing</summary>


<table align="center"><tr></tr><tr><td><dl>
<dt>:warning: Warning</dt><dd>

*This tutorial is for advanced users. It may also quickly become outdated.*
</dd></dl></td></tr></table>

#### Step 1: Rip Assets with Source Code
Follow [Step 1: Rip Assets](#step-1-rip-assets) from the base tutorial with the following changes:
- Do **NOT** change *Script Export Format* or any other options. Leave it as *Decompiled* (the default).

#### Step 2: Resolving Source Code Issues
Make the following changes to the source files in your `valheim/ExportedProject/Assets/MonoScript` directory created by the previous step. These can be done easily by opening the directory in a powerful editor (*i.e. [Visual Studio Code](https://code.visualstudio.com/) or similar*).

1. Replace all of the following occurrences in all project files (*Replace in Files*):
    1. `StructLayout(0` ⟶ `StructLayout(LayoutKind.Sequential`
    2. `StructLayout(2` ⟶ `StructLayout(LayoutKind.Explicit`
2. In `assembly_steamworks/Steamworks/Callback.cs`, delete the entire block in `private event DispatchDelegate m_Func { ... }`, replace it with `private event DispatchDelegate m_Func;`.
3. In `assembly_steamworks/Steamworks/CallResult.cs`, delete the entire block in `private event APIDispatchDelegate m_Func { ... }`, replace it with `private event APIDispatchDelegate m_Func;`.
4. In `assembly_utils/Utils.cs`, replace `CompressionLevel.Fastest` with `System.IO.Compression.CompressionLevel.Fastest`.
5. In `assembly_valheim/Heightmap.cs` delete `[ExecuteInEditMode]`.

#### Step 3: Continue the Base Tutorial
Continue the base tutorial as normal from [Step 2: Open in Unity](#step-2-open-in-unity).


### Other Tutorials

#### Youtube

##### [Valheim Modding - Ripping the game (Unity Project)](https://www.youtube.com/watch?v=TIKZruMg0k0)
[![Valheim Modding - Ripping the game (Unity Project)](https://img.youtube.com/vi/TIKZruMg0k0/0.jpg)](https://www.youtube.com/watch?v=TIKZruMg0k0)

</details>