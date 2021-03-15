This article will step you through setting up your first Valheim mod project using Visual Studio and published resources.

# **Development environment**

First, if you don't already have an install of Visual Studio 2019 on your computer, go to https://visualstudio.microsoft.com/downloads/ and download the free Community edition. Not only is the price right, it will do everything you need for mod development and more. If this is your first time touching Visual Studio, you will need to set your environment to Visual C#. The Visual Studio installer will also prompt you to pick what it calls "Workloads". The only one you need right now is the one called ".NET desktop development".

Once you can open up VS2019 to where it asks if you want to open an existing project or create a new one (among other options), close VS2019 and download the .Net Framework 4.6 SDK from https://dotnet.microsoft.com/download/visual-studio-sdks. For Valheim modding, you can use any .Net Framework version 4.5 and higher, but the published resources we'll be using all rely on 4.6. If you want to do development for other things, it's not a bad idea to also install every SDK for 4.5+, but that's not necessary for this article.

When the SDK is finished, you're ready to go. Be aware that Visual Studio is an incredibly feature-rich Integrated Development Environment (IDE), and thus, learning how to use Visual Studio's many features is outside the scope of this article. We'll cover just the bare minimum to get your mod setup, compiled, and tested in-game.


# **Setting up the Visual Studio project**

We're going to now download and use a Visual Studio project template. Download the latest release from https://github.com/Pfhoenix/ValheimModProjectTemplate/releases. You want to download the Valheim.Mod.Project.Template.zip file listed below the release notes of the most recent release. Place the zip file in your \Documents\Visual Studio 2019\Templates\ProjectTemplates\Visual C# folder. Do not unzip the file.

Open up VS2019 (if you had it open, close it and reopen it). At the project selection screen, select the option on the right-hand side to create a new project. Of the three dropdowns on the right-hand side, the left-most one selects the language of choice. Set that to C#, and then in the search bar, type in "Valheim". You should see the Valheim Mod Project Template now listed, so select that and then hit the Next button. Enter the name of your mod as the project name and then click the Create button.

When VS2019 is done, you'll be looking at an empty workspace with a loaded solution and new project on the right side Solution Explorer. Before you do anything else, find the Build menu at the top and select "Build Solution" (if you prefer keyboard shortcuts, F6 is the default shortcut to build the solution, which does a build of every project in the solution). This first time build tells VS2019 to restore any missing Nuget packages (which the project references for the DLLs you need to build a mod for Valheim). The build should complete successfully after the missing package is restored.


# **Customizing for your mod**

There's a few things you'll need to do before your barebones mod is ready for testing. In the Plugin.cs file is the Plugins class. This class is the entry point for BepInEx by extending the BaseUnityPlugin and decorating it with the BepInPlugin attribute. The first thing to change is the first string in the BepInPlugin attribute. The value set by the project template is "your.unique.mod.identifier". This string has to be unique among all mods being loaded by the BepInEx mod loader for Valheim. I recommend changing it to something along the lines of "yournameormoniker.yourmodname", but you have the freedom to set it to whatever you want, as long as your name won't match someone else's mod being used with yours.

The next thing you'll need to change is the value of the string constant ModName within the Plugin class. It is set by the project template to "My Mod". You'll want to change that to a user friendly name (use spaces, capitalize words appropriately, etc). The ModName string not only sets the friendly name of your mod to BepInEx, but is also convenient for using other utility mods, such as [Mod Config Enforcer](https://www.nexusmods.com/valheim/mods/460).

Once those are done, you're ready to start implementing your mod! If you aren't familiar with working with Harmony or BepInEx, see the related channels on the Valheim Modding discord server.