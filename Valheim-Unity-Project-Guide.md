<table align="center"><tr></tr><tr><td><dl>
<dt>:information_source: Note</dt><dd>

*This is **NOT** a guide for modding. It is a guide for getting started with custom asset creation for Valheim.*

In this guide we RIP using the Dummy Shader Setting. [Read about the differences here and what you should pick](https://github.com/Valheim-Modding/Wiki/wiki/Valheim-Unity-Project-Guide#notes-about-shaders).

Carefully read the guide and follow every step in the same order as written.

## Before you start, what is your goal with the RIP?
1. To browse assets and export textures, materials, meshes.
2. To browse assets, view MonoBehaviours, components but not export anything.
3. To export assets to a new project in order to create mod(s).

If it's 1 or 2, you can skip steps 7 and 8 and just open the project as is.<br>
If it's 3, you still want to follow steps 7 and 8.

Step 9 depends on whether you pick Yaml or Dummy.<br>
Follow it if you pick Yaml and skip it if you pick Dummy.

</dd></dl></td></tr></table>


## Prerequisites

Download/install the following:

1. [Git](https://github.com/git-guides/install-git)
    - Choose the version for your machine. Here is a quick link to the Windows download: [Install Git on Windows](https://gitforwindows.org)
    - Once Git is installed, reboot your machine and continue through this guide! Rebooting might not be needed in some cases, but it's advised.
2. [AssetRipper](https://github.com/AssetRipper/AssetRipper/releases/)
    - Download the most recent version and extract it somewhere for later.
4. [Unity Hub](https://unity3d.com/get-unity/download)
    - Click on Download Unity Hub and install it.
5. [Unity 6000.0.75f1](https://unity.com/releases/editor/whats-new/6000.0.75f1)
    - Click on the link in Install this version with Unity Hub.
    - When installing Unity, you can uncheck all optional modules.

## Step 1: Rip Assets

1. Run <kbd>AssetRipper</kbd> by launching AssetRipper.GUI.Free.exe. It will open a console window as well as a page in your browser. Click File -> Settings

![Settings](https://i.imgur.com/BzjLPWA.png)

2. Use these settings. (If you picked YAML shaders, switch the shader export format to YAML.)

![Settings](https://i.imgur.com/juJgQLP.png)

3. Go to File ⟶ Open Folder. Find your Valheim directory and select the top-level "Valheim" folder.

![Settings](https://i.imgur.com/s7fUuiQ.png)

If this error shows up, you can ignore it.

![Ignore](https://i.imgur.com/0dU48R4.png)

4. Once loaded, go to Export ⟶ Export all Files and select a new empty directory (i.e. `ValheimRIP`).

![Settings](https://i.imgur.com/0jWj5zh.png)

5. Once loaded, click Select Folder and then Export Unity Project and let it complete.

![Settings](https://i.imgur.com/L1rJWOd.png)

6. You will now have two folders inside your exported folder called AuxiliaryFiles and ExportedProject. Delete AuxiliaryFiles and rename ExportedProject to something like `ValheimRIP` and move it to its permanent location.

7. Find the manifest.json in Packages located in the folder you exported to and add these values.
   In case your manifest.json got corrupted, you can copy-paste it from [HERE](https://pastebin.com/s9bZ48Wc)
   ```
   "com.unity.ugui": "2.0.0"
   ```

![manifest.json](https://i.imgur.com/dB0xxJJ.png)

8. Delete these files + their META files in Assets/Plugins. **It is very important you do this before opening your project.**
   ```
   Unity.TextMeshPro.dll
   UnityEngine.UI.dll
   ```

9. Restoring shaders (only do this step if you picked YAML)
    1. Download [Yaml shaders](https://github.com/Valheim-Modding/Wiki/blob/669899f0f41fa7074dc3648e211fc855c90c44d8/YamlShaders.zip).
    2. Copy the content of the zip into Assets/Shader and overwrite. 

## Step 2: Open in Unity

1. Run <kbd>Unity Hub</kbd>.

2. Click on Open (or Add in new versions).  

![Unity Hub](https://i.imgur.com/KRnGBEe.png)

3. Find the folder where you moved `ValheimRIP` to.

4. Select `ValheimRIP` folder

5. If the Precompiled Assemblies Update Consent Request shows up, click Yes.

![Precompiled Assemblies Request](https://i.imgur.com/Monguuk.png)

6. If the API Update Required message box appears, click I Made a Backup. Go Ahead!.

      <img width="291" alt="2022-08-04 02_09_59-API Update Required" src="https://user-images.githubusercontent.com/1966366/182809760-ab72995d-27a2-4fa9-a0d9-15edf4ed6d74.png">

   If the Do you want to enable the backends? appears, click Yes.

   <img width="291" alt="2022-08-04 02_09_59-API Update Required" src="https://i.imgur.com/6qKXH5J.png">

7. Wait for the project to fully load (this can take up to 30 minutes).
<details>
   <summary>If the project opens in safe mode with errors, click here for troubleshooting.</summary>
If you have errors like either of the following:
<img alt="image" src="https://github.com/user-attachments/assets/e7918928-469f-488b-bbea-714862772c7c" />

You will need to take a few manual steps to resolve them. These errors are due to the ripped project containing copies of existing modules that are already installed through the package manager AND valheim assemblies defining a global attribute 'DisplayName' which collides with the unity core definition.

To resolve, you should delete plugins that have the same assembly name (in this example `Assets/Plugins/Unity.AI.Navigation.dll` & `Assets/Plugins/Unity.Timeline.dll`)

Next, you will need to resolve the attribute collision. This can be done by selecting the following assemblies in unity:
```
assembly_utils.dll
assembly_valheim.dll
assembly_guiutils.dll
assembly_googleanalytics.dll
assembly-CSharp.dll
```
In the Inspector, untick Auto Reference, then click Apply.

You project should now compile cleanly. Proceed to step 8.
</details>

8. Go to Edit → Project Settings → Graphics → Built-in Shader Settings → Deferred and change Custom Shaders to Built-in Shader.
9. Go to Edit → Project Settings → Player → Other Settings → Rendering → Color Space and change Gamma to Linear. This is the color space Valheim uses.
10. Search for `portal_wood`, open the prefab, click Particle System in the Hierarchy on the left, and check that the particles/effects look correct. Note: The particles/effects will only look correct if you used the YAML shaders. If you used the dummy shaders, you'll see white squares, but the portal material itself should still look correct.
11. While `portal_wood` is still open, select the parent object and verify that all components are present and there are no missing scripts.

11. Click Window and then open AssetBundleBrowser, click the first bundle and then Ctrl+A to select all, now delete and wait for it to finish. Depending on your system, it might take a little bit and then it will do another import session like when you first opened the rip.
    * If you don't have AssetBundleBrowser, go to the [Unity Technologies GitHub page for it](https://github.com/Unity-Technologies/AssetBundles-Browser) and follow the instructions under Installation.

12. You should now have a good RIP you can work in. There will still be a few missing materials and scripts in scenes. These are not urgent to fix, but you can if you want. For convenience, you can set all missing materials to Standard. For fonts, you can use any of the TMP ones. This step is only useful if you care about exploring scenes with working shaders and text; if you don't, you can ignore this. It's possible to fully restore scenes and correct any shaders to match vanilla. That's, however, outside the scope of this guide, and you can join any modding Discord for help with that.

13. This step is optional and not needed if your prefabs already have components; it's only for advanced users who want to do a full repair and know which options to pick. If your prefabs have missing scripts, make a new RIP instead, as that will be much faster.
    1.  Install NG Script Recovery via Package Manager from the [Unity Asset Store](https://assetstore.unity.com/packages/tools/utilities/ng-missing-script-recovery-102272)
    2.  Open NG Script Recovery from the inspector where the missing script is, or from the menu Window -> NG Tools -> NG Missing Script Recovery
    3.  In the Project tab, select "Prefab", "Asset", "GameObject in Scenes", and "Scenes". Hit the Scan button.
    4.  Hit "Start Recovery" to perform an automatic recovery.
    5.  You may see a pop-up asking you to import TMP Essentials. Click Import TMP Essentials and close the pop-up.
    6.  Finish the script recovery by manually picking the best match for any remaining broken objects until the process is finished.
    
14. [Optional] Create a copy of your `ValheimRIP` folder in the same directory. Rename the copy to something like `ValheimRIPCustom`. Your `ValheimRIP` folder will be used as a clean version of the ripped game assets and the `ValheimRIPCustom` version is where you will duplicate, create new, or edit existing assets.  

15. [Optional] Create another copy of your `ValheimRIP` and call it `ValheimTemplate`, and then delete the content of the Asset folder. You can then copy-paste this project for each mod you want to make. You then use `ValheimCustom` to export assets into your new clean project. This is beneficial as you only export what you need and don't accidentally bring in the whole game from automatic references. **Note:** You can either delete the Plugins/Scripts when cleaning the Assets folder and then bring them back when exporting the asset, or keep them intact and remember to **untick them during export**. If you import them a second time, you will get compilation errors.

16. [Optional] You can also download a fresh empty Unity 6 project with Valheim Project settings [HERE](https://github.com/CookiexMilk/ValheimTemplate). Download the folder "ValheimTemplate", rename it, and open it in the Unity Hub.

If you need further help, you can join any of the modding Discords linked [here](https://github.com/Valheim-Modding/Wiki/wiki/Modding-Discords). 

🥳 That's it. Happy modding! Keep reading for more information.

### Notes About Shaders

- Dummy shaders are editable and can be used with ShaderReplacer/Jotunn's Mocking System, but effects and particles appear broken in Unity.

- YAML shaders are not editable, but effects and particles display correctly in Unity. Use the ZIP provided earlier in the guide. Once restored, you will not need to repeat this step.

### What Should I Pick?

- Dummy If you do not care about material accuracy or are only using them as a reference, you can choose this option. It does not produce any Binary Shader Warnings on startup, but will result in purple materials if you do not replace them.

- YAML If you care about having accurate materials in your Unity RIP to use as a reference while experimenting with other shaders, this option is required. It will produce Binary Shader Warnings on startup if you do not replace them, and will also result in purple materials.

### What Next?

- Regardless of which option you choose, you will need to replace the shaders to get working materials in your game. If you launch the game without replacing them, materials will appear purple. YAML shaders will also spam Binary Shader Warnings on each startup, which can be annoying, while Dummy shaders do not.

- There are several ways to replace materials. You can switch them to Standard or experiment with other Unity shaders. Custom assets often come with their own materials. If you want to use Vanilla materials, you will need to use ShaderReplacer or Jotunn's Mocking System.

### Notes on Setting up Graphics APIs

If you are creating assets for the game, you will want to make sure your build is compatible with Vulkan and OpenGL graphics. If you do not do this for your project, then some items in the game *will* show up incorrectly, typically untextured bright pink/magenta, for some players and there will be related errors in Player.log.


1. Open your unity development project.
2. Go to Edit -> Project Settings.
3. In the Player tab find the "Other settings".
   1. Uncheck "Auto Graphics API for Windows".
   2. Under "Graphics APIs for Windows" make sure both "Direct3D11" and "Vulkan" are added.
   3. Uncheck "Auto Graphics API for Linux".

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