## This is NOT a guide for modding, but a guide for getting started on custom AssetCreation for modding

CREDITS: [@BlueAmulet](https://github.com/BlueAmulet/) for teaching me how to do this. [@Charlotte](https://github.com/LottieVixen) for helping me as well! [@GeranisaurusRex](https://github.com/nathangeranis) for getting me to make the guide.  
Valheim Modding Discord: https://discord.gg/z6urRQ9XBY

## Programs needed:  
AssetRipper 0.1.8.1 (instead of uTinyRipper): https://github.com/ds5678/AssetRipper/releases  
ILSpy 7.0: https://github.com/icsharpcode/ILSpy/releases/tag/v7.0  
Unity Hub: https://unity3d.com/get-unity/download  
Unity 2019.4.33: https://unity3d.com/unity/whats-new/2019.4.33  
BepInExPack Valheim: https://valheim.thunderstore.io/package/denikson/BepInExPack_Valheim  
Steamworks API 15.0.1: https://github.com/rlabrecque/Steamworks.NET/releases

Download **AssetRipperGUI_(operating system)x64.zip** and **ILSpy\_binaries_(version).zip**. Extract both of these to their own folders.  
Click the "Download Unity Hub" to get **UnityHubSetup.exe**.  
Click on "Manual Download" to get **denikson-BepInExPack_Valheim-(version).zip**  
Download **Steamworks.NET\_(version).unitypackage**

You should have the following files and folders:  
[[https://github.com/BlueAmulet/valheim-wiki-images/blob/main/required_files.png|alt=required_files]]  
Install Unity Hub first, then go to the Unity 2019.4.33f1 page and click the "Install this version with **Unity Hub**." link.  
### When installing the Unity Editor through Unity Hub, no Build Support modules are needed and they can all be unchecked.

## Instructions:
Open AssetRipper.exe and drag the Valheim Folder from Steam into it and "Export -> All files" to your desired folder. AssetRipper will create a new folder called "valheim" in the folder you chose, containing a new Unity project.  

Open ILSpy.exe and set it to "C# 7.3 / VS 2017.7".  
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

In your Scripts folder, search for Heightmap.cs and open the file. Remove the [ExecuteInEditMode] annotation from the class and save the file. This prevents an infinite loop from occurring and permanently freezing the editor when you open a scene that has the behaviour enabled.

In your Scripts folder, search for Utils.cs and open the file. Change `CompressionLevel.Fastest` to `System.IO.Compression.CompressionLevel.Fastest` and save the file.

### Open the project

Open Unity Hub, click "Add", and select the "valheim" folder. Set the project's Unity Version to "2019.4.33f1", and open the project.  
[[https://github.com/BlueAmulet/valheim-wiki-images/blob/main/unity_hub.png|alt=unity_hub]]  
It will ask if you want to upgrade the Project, click "Confirm". Unity will take a while as it processes all the assets. If Unity says an API Update is Required, click "I Made a Backup. Go Ahead!"

After all this you should have a working Unity Project for valheim.  

## Additional steps:  

### Shaders
AssetRipper does not handle shaders properly and will lead to several shader related errors, and invisible/pink objects.  
There are some additional steps we should take to make the Unity project more usable.  
Go to Edit -> Project Settings -> Graphics, find "Built-in Shader Settings" and set Deferred to "Built-in shader".  
[[https://github.com/BlueAmulet/valheim-wiki-images/blob/main/unity_deferred.png|alt=unity_deferred]]  
Go to Assets\Materials, select every material, and set the shader to "Standard" in the Inspector. This will make it so everything will be visible and textured.  
[[https://github.com/BlueAmulet/valheim-wiki-images/blob/main/unity_materials.png|alt=unity_materials]]

### Steamworks  
With your unity project open, double click on the Steamworks.NET .unitypackage file and wait for it to load but don't import yet otherwise you will get duplicate code.  
1. Uncheck the Assets folder. This unchecks everything underneath it.  
2. Check the Assets/Plugins/x86 and Assets/Plugins/x86_64 folders.  
3. Click import

[[https://github.com/nearbear/valheim-wiki-images/blob/main/steamworks-import.png|alt=import_steamworks]]