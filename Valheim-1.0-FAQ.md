Have a question not published here? Find some help on one of the [modding discords](https://github.com/Valheim-Modding/Wiki/wiki/Modding-Discords)! Stay tuned for more information as this page gets updated.

## I just started playing the 1.0 update!

### Can I play 1.0 with my old mods from years ago?

Likely not. There were some breaking changes that are affecting some older mods. There is a chance that some mods will not need updates, but this will be on a case by case basis. The more mods you have the greater likelihood that you will have an issue lurking in your list. See [Client Troubleshooting](https://github.com/Valheim-Modding/Wiki/wiki/Client-Troubleshooting) for steps on finding and fixing issues.

### When will mods be updated?

Every author will have different availability. Some will only need a handful of days to push updates, others may need a few months. If you are waiting on specific mods to update find that author's contact (likely a discord) and look for their announcements on progress.

### How can I get the old game version?

In Steam go to the Properties (Settings) for Valheim, find the "Game Version & Betas" tab, select ``default_pre1_0``, wait for the game to update. You can see what version of Valheim launches on the main screen. Check it is 0.221.12 from February 19th (NOT the 2nd!).

### Can I stay on the old game version?

Yes, be sure NOT to update any mods as they are not always backwards compatible. Make sure all your mods were published before September 9th to avoid issues.

### Does Bepinex still work?

Yes the old pack still loads. However, there was an update to the pack made for Valheim so be sure to update to that! Authors will start compiling against the newer version. When you see this pack get updated it is usually best to pull the update, even if your mods still have a dependency on the old version.

### Do I still need Sears Catalog?

Nope! The game update now includes this feature and some other nice QOL changes. Fancy that.

### Do the YamlDotNet and JsonDotNET packages need updates?

No! These are libraries to read and write .yml and .json files respectively. Many mods rely on these packages for configurations. They are highly independent from Valheim updates and rarely break.

### Can I update an old mod and publish a fix?

Sometimes. Please check the license for the mod before taking someone's work. If you cannot find a github with the source code the mod is likely non-permissible and cannot be used to create your own mod. If you CAN find a github and there is no listed license then the mod is also considered closed source and non-permissible. If they do have a license you will need to read it to understand how the code and assets are allowed to be used.

It is always courteous to first reach out to the author and ask if you can update their mod. Many authors may have their code as open source to encourage collaboration, but do not appreciate re-uploads of their packages - especially around large game updates requiring extra time to fix all of their mods.

## I have updated to 1.0, but need help!

### The game updated again!?

Valheim is going through rapid bug fixes which are highly likely to break mods. Even if it was working just the other day your mods might not be working after a new update. You can temporarily take the previous version of the game by following the instructions above, but select the ``default_old`` branch. Again, avoid mod updates when you do this. Note this branch will be unstable and also constantly changing as the game updates.

### What does this "Deprecated" flag mean on Thunderstore?

When a mod is marked Deprecated it can mean several different things including:

* The mod is known to be broken.
* The mod will no longer be getting updates from the author (but may still work).

It is not ideal and leaves a lot of questions, but know if you see this tag on a mod to use caution. The mod may get a future update and become un-deprecated at any time, but if you see that tag you may want to find an alternative download either from another author or another mod site.

### My Dependencies have updates, but the mods reference an old version?

This happens a lot. Authors have to update their mod pages (the entire mod if using thunderstore) to reference the newest versions of a dependency. For example, the Jotunn mod library will get support for a new feature or bug fix setting it to version 2.30.1, but the mods relying on it request version 2.30.0.

It is usually best to keep your dependencies up to date for each mod.

## I have more questions!

### Can I play modded and get Steam Achievements?

Achievements are blocked when you are cheating with devcommands, have world modifiers not obtained through normal means, or the game is detected as modded. There may be more changes to how this works in vanilla.

Hot patch 1.0.12 added a new console command in vanilla to enable achievements on cheated characters ``yesiuseddevcommandsbutiwantmyachievementsanyway``. To apply use the console command ``devcommands`` first, then the new command. If you cannot open the console with F5 you can use the chat by appending a ``/`` such as ``/devcommands``. This is the only way to enable achievements in vanilla once any of the above conditions are met unless you start a fresh world and character (and do not cheat again).

If you would like instead to use a mod to do this for you there are different options:

- [Achievement Enabler Thunderstore](https://thunderstore.io/c/Valheim/p/MidnightMods/AchievementEnabler/) & [Achievement Enabler Nexus](https://www.nexusmods.com/Valheim/mods/3609)
- [Unshamed](https://valheim.hexium.gg/mods/Azumatt/Unshamed) by Azumatt
- [VentureValheim's Version](https://thunderstore.io/c/valheim/p/VentureValheim/YesIModButWantAchievementsAnyways/) which still disables when cheats are used (good for people who do a lot of mod testing and still want to earn their achievements through normal play)

### Where can I find Azumatt, Smoothbrain, and Odin's Plus mods!?!?!? What's Hexium?

These mod updates can be found on [Hexium](https://Valheim.hexium.gg/), a new mod hosting site. The Gale mod manager can pull from both Thunderstore and Hexium if you are looking for one. Find the download at any of these valid locations: 

[Gale's Github](https://github.com/Kesomannen/gale/releases/tag/1.23.3)

[Hexium's Website](https://hexium.gg/mod-manager)

[Thunderstore's Website](https://thunderstore.io/c/valheim/p/Kesomannen/GaleModManager/)