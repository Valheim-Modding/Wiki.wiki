## Introduction

This article is based upon [turning a release build into debug build](https://github.com/dnSpy/dnSpy/wiki/Debugging-Unity-Games#turning-a-release-build-into-a-debug-build), and [Debugging Unity Games](https://bepinex.github.io/bepinex_docs/master/articles/advanced/debug/plugins_vs.html).

Some users (like myself) have experienced extreme difficulty attempting to get visual studio to debug BepInEx plugins, and in some cases VS2019 simply refuses to attach to a unity process:

![Image showing Visual studio installer, showing unity tools is installed](https://github.com/Valheim-Modding/Wiki/blob/main/Debugging.Plugins/VSInstaller.PNG)
![Image showing visual studio's debug menu, absent the "Attach to Unity Debug" option](https://github.com/Valheim-Modding/Wiki/blob/main/Debugging.Plugins/VSAttachUnity.png)

In this case, the current solution is to [switch to a different(Better?) IDE, called Rider](https://www.jetbrains.com/rider/nextversion/). If someone finds a way to resolve this issue, please update this wiki and inform the community of your discovery.

This issue is further complicated by instructions for running Valheim under debug mode being unclear, or user actions being imprecise to what the steps actually require. This guide attempts to address these problems and integrate debugging directly into the development workflow in order to increase developer productivity.



## Converting Valheim into a release build

* Follow the instructions required to apply BepInEx to valheim.
* Download [Unity 2019.4.20](https://unity3d.com/get-unity/download/archive) from the unity archive and install it.
* Navigate to `<unity-install-dir>\Editor\Data\PlaybackEngines\windowsstandalonesupport\Variations\win64_development_mono\Data`
* Copy both `Managed` and `Resources` directories, placing them into `<valheim-install-dir>\valheim_Data` and overwriting 32 files.
* Copy/move `WindowsPlayer.exe` ontop of `<valheim-install-dir>\valheim.exe`, renaming and overwriting as required.
* Copy `UnityPlayer.dll` ontop of `<valheim-install-dir>\UnityPlayer.dll`, overwriting the original. **DO NOT RENAME THIS TO VALHEIM**
* Copy `WinPixEventRuntime.dll` and paste it into `<valheim-install-dir>`
* Open `<valheim-install-dir>\valheim_Data\boot.config` and append the line: `player-connection-debug=1` and save.
* Launch the game
* Observe in the bottom right hand corner you are running in *Development Build*:

![Image showing Valheim's bottom right hand corner displaying "Development Build"](https://github.com/Valheim-Modding/Wiki/blob/main/Debugging.Plugins/Development.Build.png)

## Compiling symbols alongside your project

* First, grab [pdb2mdb](https://gist.github.com/jbevain/ba23149da8369e4a966f#file-pdb2mdb-exe) and place it in the root of your solution.
If you are using [this Rider template](https://github.com/Valheim-Modding/Wiki/blob/main/Debugging.Plugins/ValheimPluginTemplate.zip), then the PostBuild should already be setup, and you can skip the following step.
If your project is based from another template, or you rolled your own, then bellow is meant to automate the debug and release process. If you structure your binary/build directories such that the various metadata required for upload are present and in the correct location for archiving, the build events bellow should be able to be tailored to your needs.

* Add a property group which contains the following PostBuild:
```
  <PropertyGroup>
    <PostBuildEvent>
      if $(ConfigurationName) == Release (
      powershell Compress-Archive -Path '$(ProjectDir)Package\*' -DestinationPath '$(SolutionDir)PublishOutput\$(ProjectName).zip' -Force)
      if $(ConfigurationName) == Debug del "$(TargetPath).mdb"
      if $(ConfigurationName) == Debug $(SolutionDir)pdb2mdb.exe "$(TargetPath)"
      xcopy "$(TargetDir)" "$(GameDir)\Bepinex\plugins\$(ProjectName)\" /q /s /y /i
      xcopy "$(ProjectDir)README.md" "$(ProjectDir)Package\" /q /y /i
    </PostBuildEvent>
  </PropertyGroup>
```
* Go to your project debug configuration, (and click advanced for VS users) and ensure that Debug symbols are enabled and set to produce `.pdb`.
![Image showing Rider Debug configuration has generation of debug symbols enabled and set to PDB only](https://github.com/Valheim-Modding/Wiki/blob/main/Debugging.Plugins/PDB.Only.png)
* Create a breakpoint, during some event after the main menu has loaded. Attaching the process prior to the main menu loading results in error.
* Build the project, and observe the `.mdb` file sitting alongside your plugin in the plugins directory.
* Launch the game
* Click the Unity symbol at the top: ![Rider's "attach to Unity process button"](https://github.com/paddywaan/Wiki/blob/main/Debugging.Plugins/Rider.AttachToUnityProcess.png), and attach to Valheim:

![](https://github.com/Valheim-Modding/Wiki/blob/main/Debugging.Plugins/Rider.AttachDebug.png)
* When your breakpoint is hit, the game will freeze and you will be able to proceed with debugging your plugin.
