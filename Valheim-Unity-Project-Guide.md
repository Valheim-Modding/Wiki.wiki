## This is NOT a guide for modding, but a guide for getting started on custom AssetCreation for modding

CREDITS: [@BlueAmulet](https://github.com/BlueAmulet/) for teaching me how to do this. [@Charlotte](https://github.com/LottieVixen) for helping me as well! [@GeranisaurusRex](https://github.com/nathangeranis) for getting me to make the guide.  
Valheim Modding Discord: https://discord.gg/z6urRQ9XBY

## Programs needed (exact version):  
* AssetRipper 0.1.9.1 (instead of uTinyRipper): https://github.com/AssetRipper/AssetRipper/releases/tag/0.1.9.1
* ILSpy 7.0: https://github.com/icsharpcode/ILSpy/releases/tag/v7.0
* Unity Hub latest: https://unity3d.com/get-unity/download
* Unity 2019.4.31: https://unity3d.com/unity/whats-new/2019.4.31
* BepInExPack Valheim latest: https://valheim.thunderstore.io/package/denikson/BepInExPack_Valheim

Download **AssetRipperGUI_(operating system)x64.zip** and **ILSpy\_binaries_(version).zip**. Extract both of these to their own folders.  
Click the "Download Unity Hub" to get **UnityHubSetup.exe**.  
Click on "Manual Download" to get **denikson-BepInExPack_Valheim-(version).zip**  

Install Unity Hub first, then go to the Unity 2019.4.31f1 page and click the "Install this version with **Unity Hub**." link.

### When installing the Unity Editor through Unity Hub, no Build Support modules are needed and they can all be unchecked.

## Instructions:
Open AssetRipper.exe and drag the whole Valheim folder from Steam into it and `Export -> All files` to your desired folder. AssetRipper will create a new folder called "valheim" in the folder you chose, containing a new Unity project.  

Open ILSpy.exe and set it to `C# 7.3 / VS 2017.7`.  
[[https://github.com/BlueAmulet/valheim-wiki-images/blob/main/ilspy_settings.png|alt=ilspy_settings]]  
Select all Assemblies in the list if any, right click, and click Remove. Go to Valheim's Managed folder, and drag all the dlls starting with assembly_ (not Assembly-CSharp.dll) into ILSpy's Assemblies list.  
Go to "denikson-BepInExPack\_Valheim\BepInExPack\_Valheim\unstripped_corlib" and drag "mscorlib.dll" to the Assemblies list.  
Select all assemblies starting with "assembly_", right click and click "Save Code". Save the "Solution.sln" to your "valheim\Assets\Scripts" folder. ILSpy will complain the target folder is not empty and that files will be overwritten, this is exactly what we want, so click Yes.  
[[https://github.com/BlueAmulet/valheim-wiki-images/blob/main/ilspy_overwrite.png|alt=ilspy_overwrite]]

### Cleaning scripts

Now in Windows Explorer, go to the "valheim\Assets\Scripts" folder, and delete the "Solution.sln" file.

Type ```*`*.cs``` into the search bar and delete each result.

![](https://i.imgur.com/stJSY8d.png)

Type ```Properties``` into the search bar and delete all the Properties folders in the search result.

![](https://i.imgur.com/rMDPqyv.png)

In your Scripts folder, search for Heightmap.cs and open the file. Remove the `[ExecuteInEditMode]` annotation from the class and save the file. This prevents an infinite loop from occurring and permanently freezing the editor when you open a scene that has the behaviour enabled.

In your Scripts folder, search for Utils.cs and open the file. Change `CompressionLevel.Fastest` to `System.IO.Compression.CompressionLevel.Fastest` and save the file.

In your Scripts folder, search for Terminal.cs and open the file. Remove all occurrences of `count(` (the function and 3 of its usages).

### Open the project

Open Unity Hub, click "Add", and select the "valheim" folder. Set the project's Unity Version to "2019.4.31f1", and open the project.  
[[https://github.com/Valheim-Modding/Wiki/blob/main/UnityProjectGuide/unityhub_add_project.png|alt=unityhub_add_project]]  
It will ask if you want to upgrade the Project, click "Confirm". Unity will take a while as it processes all the assets. If Unity says an API Update is Required, click "I Made a Backup. Go Ahead!"

### Shaders
There are some additional steps we should take to make the Unity project more usable.  
Go to Edit -> Project Settings -> Graphics, find "Built-in Shader Settings" and set Deferred to "Built-in shader".  
[[https://github.com/BlueAmulet/valheim-wiki-images/blob/main/unity_deferred.png|alt=unity_deferred]]  
While we are here, we should provide compatibility with Vulkan. Click on "Player" found on the left-hand side. Scroll down until you see the section "Other Settings" uncheck "Auto Graphics API for Windows" and "Auto Graphics API for Linux" it should look like what we have below.
![image](https://user-images.githubusercontent.com/80414405/154412412-c2d46532-9da7-4b8f-950a-23633290f819.png)
Next, click the plus icon on the right and select Vulkan from the list. Notice that Linux already has Vulkan listed.
![image](https://user-images.githubusercontent.com/80414405/154412690-b639dfdc-b6ab-4003-a462-3ccc9ee1803f.png)

Go to Window -> Package Manager and install the "Post Processing" package from Unity.  
[[https://github.com/Valheim-Modding/Wiki/blob/main/UnityProjectGuide/unity_install_postprocessing.png|alt=unity_install_postprocessing]]  
Open `Assets/Scene/Scenes/start`, locate the `Main Camera` GameObject and remove the following components from it: `Camera Effects`, `Depth Of Field`, `SunShafts`, `PostProcessing` and save the scene  
[[https://github.com/Valheim-Modding/Wiki/blob/main/UnityProjectGuide/unity_camera_start.png|alt=unity_camera_start]]  
Do the same in `Assets/Scene/Scenes/main`  
[[https://github.com/Valheim-Modding/Wiki/blob/main/UnityProjectGuide/unity_camera_main.png|alt=unity_camera_main]]  

After all this you should have a working Unity Project for valheim.


### Custom Asset Creation Tools

Like most people who have gotten this far, you plan on making your own assets to bring into the game. In order to export the prefabs into an asset bundle, you will need a tool called "Asset Bundle Browser"

Navigate to Window -> Package Manager and install the "Asset Bundle Browser" package from Unity. This allows for us to click on our prefabs in the object viewer window and add them to an asset bundle to be exported. This can later be found by going back to Window -> "Asset Bundle Browser"

![image](https://user-images.githubusercontent.com/80414405/154413873-c9c65265-b54b-47b6-89af-388cd0c95eba.png)

