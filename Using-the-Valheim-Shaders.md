# Using Valheim's built in shaders 

***


Sometimes in your modding adventures you might wish to use one of Valheims custom built shaders to complete the in game feel of your object

A few of the shaders I have found myself using often are the Custom/Creature, Custom/Piece, Custom/LitParticles


So I have written a tool that will allow us to actually make use of these shaders by applying them at runtime to your objects. 


This tool comes in the format of a .dll file that will serve a dual purpose:
1. Will be used in your unity project as a reference on your GameObjects
2. Will be repacked inside your mod so your GameObjects know how to find the script reference.


## Unity Portion
***

First you will need to download the attached ShaderReplacer.dll file and drag and drop it into your Unity project folder. I chose to put mine into the folder called Assemblies where I keep all my Valheim assemblies (some of you use a scripts folder instead of the assemblies, this technique will work with your style as well)

![image](https://user-images.githubusercontent.com/67915879/163570248-3d0f0c9c-0a3f-400d-9f06-0528faaf363f.png)

As you can see The ShaderReplacer.dll is now in my unity project and it looks like I can fold it down to see the script contents of the dll 

![image](https://user-images.githubusercontent.com/67915879/163570322-9b5a7749-ff5b-4a8d-a740-d278e900dac2.png)


Now we have our tool placed in Unity. Lets use it!

For my Example I am working with a weapon item, 
Weapons in Valheim use the Custom/Creature shader (idk why) 
You will notice in Unity the object looks VERY off.... that is because the shaders that get exported with asset ripper are merely dummy shaders. They do not actually contain the code to compile into the custom shader that we see in game 

so with that in mind your Unity Preview will look very off 

Let's apply ShaderReplacer to our object
The way That I am choosing to do this in my object is to find the first rendered item that uses a shader I wish to apply 
In my hierarchy that is BronzeCestus
![image](https://user-images.githubusercontent.com/67915879/163570901-3578ab34-86be-44da-a534-87d5faa8ced6.png)

I will go to the "Add Component" button and then choose ShaderReplacer
![image](https://user-images.githubusercontent.com/67915879/163570974-2ac25b0f-c356-4a13-8937-0a15ea78d54d.png)


Once this component is added we need to tell it the total count of Renderer's to use (in my case I have 2 objects so that's 2x renderers an object that goes on left hand and right hand all within my hierarchy) 
![image](https://user-images.githubusercontent.com/67915879/163571100-c31d95a0-0057-4eb0-940b-5b10a8ab39a6.png)

Next I will click this radio button to the right hand side of each element slot
![image](https://user-images.githubusercontent.com/67915879/163571132-9826714b-72e6-405f-9725-5804dbbee990.png)


You should see a window similar to this pop up

![image](https://user-images.githubusercontent.com/67915879/163571173-d6ba385d-f9ff-43c5-9c09-837374dc49f9.png)


Since we are selecting from our own hierarchy we can know that there is 3 renderers 

1x for when the object is on the ground (I dont care about this one) 

and 2x for when the object is worn by player (1 for left hand 1 for right hand) 

So I will elect BronzeCestus and BrnozeCestus.001 as the renderers for my ShaderReplacer as they are the actual in game objects I need the shader replaced on. 
![image](https://user-images.githubusercontent.com/67915879/163571372-eb8e7567-a61a-4d8e-8042-a05936cbda03.png)

Now you can see that the Component is setup within Unity

After this I can compile my asset bundle and go to my preferred IDE and start working on my mod.


# Code Portion
***

You will need to install the NuGet package ILRepack.Lib.MSBuild.Task

This will enable you to repack the ShaderReplacer.dll into your mod once it is compiled 


Once you have added that NuGet package you should then copy ShaderReplacer.dll into your project 
![image](https://user-images.githubusercontent.com/67915879/163571681-00a81038-254b-4d58-bfa6-8108bc0140be.png)

For easy copying I have set it as a reference in order to ensure the dll gets copied to my build directory every build
![image](https://user-images.githubusercontent.com/67915879/163572510-de1bb1f9-78bb-4b12-877e-74368921d004.png)



Once you have completed those steps create a file called ILRepack.targets in the root of your project folder
![image](https://user-images.githubusercontent.com/67915879/163571803-288d2fb7-d6e7-4d1b-86e1-2a18d95d276c.png)


paste the following code into that file 

`<?xml version="1.0" encoding="utf-8"?>`
`<Project xmlns="http://schemas.microsoft.com/developer/msbuild/2003">`
    `<Target Name="ILRepacker" AfterTargets="Build">`
        `<ItemGroup>`
            `<InputAssemblies Include="$(TargetPath)" />`
            `<InputAssemblies Include="$(OutputPath)\ShaderReplacer.dll" />`
        `</ItemGroup>`
        `<ILRepack Parallel="true" DebugInfo="true" Internalize="true" InputAssemblies="@(InputAssemblies)" OutputFile="$(TargetPath)" TargetKind="SameAsPrimaryAssembly" LibraryPath="$(OutputPath)" />`
    `</Target>`
`</Project>`

and shader replacer will be working for you :D 

# Troubleshooting Custom/Piece material gotcha: _RippleDistance

When adjacent submeshes use different Vanilla Custom/Piece materials, also compare their vertex-deformation properties as well as their visual properties. In one of my custom pieces, logwall used _RippleDistance 0.05 while an adjacent metal material used 0. The wood vertices were displaced but not the metal vertices, opening the seam between the submeshes. The gap looked like transparency/reflection artifacts because the objects behind it became visible. Disabling the wood deformation for that piece fixed the issue. Helps especially when mixing Vanilla materials on touching submeshes.


https://github.com/sbtoonz/ShaderReplacer

[ShaderReplacer.zip](https://github.com/Valheim-Modding/Wiki/files/8495961/ShaderReplacer.zip)

