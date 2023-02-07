# Arargd's TME Guide Part 1

In this guide I will be showing all of the setup from start to finish on getting a content mod running.
It is a bit lengthy, however once you have setup most listed in this guide, you won't have to do it again.
This guide will only be showing how to get a simple sample weapon mod without going into specifics on certain parts, I will be creating parts for each of the types of custom content a modder might want to make seperately in more detail (Melee Weapons, Ranged Weapons, Unit-bases, clothing, abilities, etc). There will also be a part dedicated to making custom code for your modded content created at some point as well.

Below are the resources that I will be using in this guide, I will explain why I use them and what their purpose is more in-depth later on in the guide.

**BE SURE TO DOWNLOAD THIS REPO'S FILES AS THEY WILL BE REQUIRED IN THIS GUIDE!**

**Resources used in this guide**
1. Unity Editor (version specific to the game, I will get into this later)
2. A code editing program (One used is Visual Studio)
3. BepInEx (TABS mod loader)
3. AssetBundles building code (`Bundler.cs` located in this repo under the editor folder)
4. AssetBundles loading code, and mod template for loading our modded stuff in (Repo files `Main.cs`, `TME.cs`, `Loader.cs`)
5. ThunderKit (this is for loading TABS code into Unity, and while you can do this without it, it just makes it straightforward), 
6. Sample weapon assets (`crusadersword-TME.unitypackage`) (Thanks to BD for providing this asset!)

# **Section 1: Installing VS/Unity**

## **Visual Studio / Code Editor**
For starters I'd recommend getting Visual Studio installed with .NET options and Unity options. I won't go into depth how to install all of this has lots of documentation for setting up for Unity environments all over the web. I implore you to go use (better guides) for this sort of thing than I'll ever be able to do. 
If you prefer another code editor to Visual Studio you may do so, but I will be using Visual Studio in this guide. 

Really what we want from Visual Studio is the ability to use it in Unity and to create our mod with it separately. If you have done this right, when you create scripts in Unity it will pull Visual Studio up. Also, for making our mods when you open Visual Studio up and select create a new project you see "Class Library" as one of the options.

![](https://i.imgur.com/FVm7NBL.png)

If you can do both of these things, you've probably got Visual Studio setup properly.

## **Unity Editor**
To even know if you're Visual Studio works with Unity, we're going to need to install Unity. [This link](https://unity.com/download) will lead you there. 
This is also the application we'll be doing all of our editing and mod making in. 

Once you've got it installed you should have **Unity Hub** which is where we will start by installing the version we need for **TABS**

First thing, before we can begin that, is that we need to find out what version **TABS** is using

You're going to want to navigate to where your **TABS** .exe file is. If you do not know how to access your files, this is very important and you will be doing this a lot. I recommend following the first 3 steps of [this guide](https://steamcommunity.com/sharedfiles/filedetails/?id=760447682) and getting your way there.

Once there, you're going to want to find a file named `TotallyAccurateBattleSimulator.exe` and right click it and click properties. The next step is clicking on the little tab named `Details` on the top row and finding the `Product Version`/`File Version`

![](https://i.imgur.com/YPVTgpP.png)

The numbers from this we want are the first 3 sets. So for this instance it is` 2019.4.33`
This is the unity version the game was made with, and conversely the version we need to download.
So now, back to our `Unity Hub`, open it up and navigate to `Installs` and then `Add`

![](https://i.imgur.com/gyb1RmQ.png)

now odds are, you wont see the version you got above as one of the options. You will likely need to head to their [download archive](https://unity.com/releases/editor/archive) link

![](https://i.imgur.com/N3Vwr7B.png)

From here you want to navigate through the years and then from there the version until you find the one that correlates to the version we got earlier
For me it was this, I click the Unity Hub button, and voila it starts installing

![](https://i.imgur.com/K7jEENp.png)


# **Section 2: Creating/Setting UP the Unity Project**

Now that we have gotten our precursors setup for the Unity Project, we can began making and setting it up.

We're going to navigate to `Projects` in our Unity Hub (on the left hand side), from here you should see a blue button on the right that says `new`, and a `dropdown arrow` to its right. Click the dropdown arrow and select the version you downloaded for **TABS** if it exists.

if for some reason the dropdown arrow doesn't exist, and you're certain you downloaded the correct version, then clicking **new** should work. (If you don't have the right version it will mess with ThunderKit and other issues will pop-up)

Make sure the template is 3D, set your project location / project name (neither location nor name matter, they can be whatever you want) and then click `Create`

![](https://i.imgur.com/1P2dyoo.png)

Once its done loading you have the opportunity to test if your visual studio works with scripts, (if you haven't already). To do so, Right click into assets, select `create` (top option) `-> C# Script` (second option)` -> name it whatever you want -> double click it`, and it should open up visual studio. If not be sure to set this up if you intend on writing any actual code in the editor itself!

If it works, you can just delete the file and move-on to our setup for loading **TABS** code into the editor!

## **Sub-Section A: ThunderKit**

For this section we'll be using `ThunderKit`, however I wont go into all the specifics that thunderkit provides. The way I install and use this in this tutorial may or may not be ideal, so please check out their tutorial (https://github.com/PassivePicasso/ThunderKit) if you have any issues or want to utilize more of thunderkit. I personally do not use it for more than importing the dlls, but maybe you will need / find its features more helpful.

Also it is very possible to do this without using ThunderKit. 
You may manually do this process, but for sake of simplicity I will be using ThunderKit to import dlls into the project easily/quickly. 

For starters we need to actually get ThunderKit into the project.

First, right click `Packages` and then click `show in folder`

![](https://i.imgur.com/cmmnaWB.png)

Open the packages folder, and then right click the `manifest.json` file and edit with notepad/equivalent text editor. Copy and paste `"com.passivepicasso.thunderkit":"https://github.com/PassivePicasso/ThunderKit.git",` to the top-line of the editor

![](https://i.imgur.com/0OSkkSa.png)

Save the file, and click back onto Unity (it should start loading thunderkit in)
A ThunderKit window should pop up, select `ThunderKit Settings` on the left side and click `Browse`

![](https://i.imgur.com/Qumfo8I.png)

Navigate to the TABS game folder with the TABS .exe file again. I recommend opening the location via steam and then pasting it into the top bar of your file explorer. Select `TotallyAccurateBattleSimulator.exe` and click `Open`. The program should fill out the details as shown in the image below (the file path is specific to your installation of TABS), and if for whatever reason it doesn't you can fill out the details manually.

Next you want to click `Import`

![](https://i.imgur.com/uuUMf1K.png)

Now the project will begin loading all of the required files and you will have TABS code directly in the editor project!
If you encounter any errors with duplicate files, something along the lines of *"there are multiple precompiled assemblies"* you may want to reinstall **TABS** to erase any weird files that got moved around. If you get an error with `Cinemachine` you can safely ignore it. 

If it works as intended when you right click in the bottom bar (like we did earlier), and click create, you should see a lot of new menus.


![](https://i.imgur.com/RntVK4P.png)


## **Sub-Section B: Playing with some samples**

In this section I'll be very quickly glossing over importing the samples and looking at them, I will be doing a more in-depth portion later in the guide
(And for right now its just the one sword, I will add more as I learn and add more things to the guide) (Thanks BD for providing the sword)

First you're going to want to download this repo's files if you haven't. Inside of it is a file called `crusadersword-TME.unitypackage` (a custom weapon example), you should be able to double click it while your project is open, and it will show an option to import the asset. It will create several folder paths for storing the sample. 

Navigate to `Assets->TABSModdingEssentials->Samples->Prefabs` and open `CrusaderSword`

From here you should see all of the scripts and settings associated with the sword. This is the heart of the content and of the modding this way.

if you select `CrusaderSword` you should see `MeleeWeapon` this is one of the main scripts used for editing the melee weapon. Feel free to poke around and look at the settings for this sample object. I recommend not changing anything on this sample asset, and rather creating a duplicate of it first. (If you ever mess the sample asset up you can delete it and re-import) There are lots of settings and things you can mess with now that we have scripts enabled. You can also use the UnityEditor for all sorts of things such as custom models, materials, particle systems, and more. 

I will go more in-depth on this process later on. For now feel free to see whats possible.

![](https://i.imgur.com/tFzOTDk.png)

## **Sub-Section C: AssetBundles**

AssetBundles are Unity's way of exporting assets out of the Unity Editor, and importing assets into the game. First we need to setup the export portion from within our project, and later I'll give you some code that will automatically import and sort the assets into the game.

First place the file you downloaded from this repo named `Bundler.cs` (its inside of the folder called Editor). You'll want to place `Bundler.cs` in the folder of your Unity project where you intend to place all of your scripts, no particular location is necessary. 

I just placed this file in TABSModdingEssentials, but you may have a specific folder you'd like instead. 

![](https://i.imgur.com/gmoINQd.png)

Next we're going to want to make a folder for our AssetBundles to be exported in. This folder is specific to the script we just imported, so please create "AssetBundler" in Assets. This is done by right clicking `Assets` and clicking create->Folder, then name it `AssetBundler` exactly. We can leave this folder alone/empty for now.

![](https://i.imgur.com/Wze8nJK.png)

Navigate back to the folder where you placed your `Bundler.cs` file. 
Right click in said folder, and click `create->Assembly Definition` and then name it what you want your mod to be named.
Once you've done this, you should have a new button under the `Assets` bar on the top, at the very bottom `Build AssetBundles`, 
**Don't bother clicking this just yet, because we need to assign the object we want to actually want to bundle first**

![](https://i.imgur.com/3qPzbyB.png)

To mark an asset for assetbundling, we're going to need to navigate to one. And for that matter have one to mark.
Navigate back to our crusader sword at `Assets\TABSModdingEssentials\Samples\Prefabs` select it to where it highlights blue and press (ctrl + d)
this will create a duplicate asset that we can modify and bundle. 
Name it whatever you want to begin with

Now that we have created a clone of our example, we need to make its GUID unique before marking it to be bundled. 
Otherwise it would conflict with other users who happen to have the same id. 

To do this we need to double click it to open its prefab, then scroll on the right side until you see `Weapon Item` 
navigate through `Entity-> GUID -> ID` and input a random number roughly as long as the one already there. (Not too long or it will error)

![](https://i.imgur.com/ywsOWxS.png)

Hopefully the number is long enough to not conflict with anyone's asset, however it is not impossible. 
If there is ever an error with same key being added in the dictionary, try putting another number here. 

Ideally this number would be generated everytime this script is added, however it unfortunately does not, so you **HAVE TO CHANGE THIS NUMBER** on every new **weapon, projectile, unit, faction, etc** that you make to be completely unique to their asset

Now that we've ensured the asset will be unique and will load properly later on, we can finally mark this prefab to be bundled!

Click on the prefab we just adjusted the ID on where it is highlighted blue, upon doing so you should see an option called "AssetBundle" on the bottom right side with a preview of the asset

![](https://i.imgur.com/MQlom1x.png)

click where it says "none" and click "new" and type in the name you want your assetbundle to be
once you've done that it should have the name you've put as its assetbundle, this marks our bundler to bundle this as an asset

![](https://i.imgur.com/jyIJb2B.png)

Now you can select  the `Assets` bar on the top, at the very bottom `Build AssetBundles` and press that button
in our Assets/AssetBundler folder you will see 4 new objects 
the one with our modded object is the one with its name, and is completely blank

![](https://i.imgur.com/9FXkfAp.png)

This is needed in the next section in the guide where we use said asset to import into the game via our mod. This is basically the file that contains the models, materials, and settings for our weapon.


# **Section 3: Creating our mod and loading it into the game!**

This is the final section for setup, it will show you the steps for creating the mod file itself and will provide a template that has many useful features

This portion is specifically for Visual Studio 2022, if you're using a different code editor you may have to research which projects specifically, but the code I provide should work regardless

First open up Visual Studio then `Create New Project -> Class Library`

![](https://i.imgur.com/CUhmatA.png)

Next it will ask for your Project Name, input the name you wish mod to be. Earlier we created an Assembly Definition, naming it to be the exact same will be useful later on when creating custom scripts. **This will also be the name of the file you get upon building the code, so choose wisely its annoying to change**

Click `Next` and then under `Framework` click the dropdown and select `.NET Standard 2.0 -> Create`
you should get an empty project with a simple `Class1` file, go ahead and right click `Class1.cs` on the right side under the solution explorer and click `Delete`

![](https://i.imgur.com/ehYBJt4.png)

From here you're going to want to utilize the 3 files, `Main.cs, Loader.cs, and TME.cs` from this repo's files.

After downloading these, right click the side where we just deleted Class1 and click `add -> existing item` and then click on the three template files and add them
(you can hold shift and select all three to add them all at once)

you should get a load of red errors on the bottom, this is normal because we haven't setup our references just yet, before we do that. Let's fill out some of the spaces that have INSERT before them. Select each .cs file by double clicking on them on the right bar and find each place that says  `namespace PROJECTNAMEHERE`

replace `PROJECTNAMEHERE` with your project name you made earlier, for my example its `CoolTABSMod`
The second thing you need to replace is `INSERTMODNAME` located once in `Main.cs`, and 4 times in `Loader.cs`
replace this to a unique mod name and this should cover all of our insert names

Now we can move onto fixing our reference errors, part of this comes from BepInEx and part from TABS. 
First we will fix our BepInEx references.
You will need to download [BepInEx](https://github.com/BepInEx/BepInEx/releases) and have it setup to load our mod later and for fixing our reference errors that we currently have.

**Be sure to download BepInEx v5.4.21!**

After downloading BepInEx, if you haven't got these files located in your TABS folder with the `TotallyAccurateBattleSimulator.exe` place the files `doorstop_config.ini`, `winhttp.dll`, and folder `BepInEx` in the same folder as the .exe

![](https://i.imgur.com/lagcjbV.png)

Now we can reference BepInEx in our project by right clicking on the dependencies on the right side, and clicking `Add Project Reference`

![](https://i.imgur.com/RN0Du5K.png)

Click `Browse` navigate to that BepInEx folder we just placed next to the .exe, open it, open the folder named `core` and select `"MonoMod.Utils.dll" "0Harmony.dll" "BepInEx.dll" "Mono.Cecil.dll" "Mono.Cecil.Mdb.dll" "Mono.Cecil.Pdb.dll" "Mono.Cecil.Rocks.dll" "MonoMod.RuntimeDetour.dll" ` and click add. (I recommend holding down ctrl to be able to select each dll and add them all at once instead of over and over)

Now we need to reference our Unity/TABS scripts. Do the same as before and `Add Project Reference` but this time navigate to where our TABS .exe is, then `TotallyAccurateBattleSimulator_Data` -> `Managed`
Add the following `Assembly-CSharp.dll, UnityEngine.dll, UnityEngine.CoreModule.dll, UnityEngine.AssetBundleModule, UnityEngine.InputLegacyModule.dll, Sirenix.Serialization.dll`

From here we're going to build the project to ensure that there are no-errors. 
To do so click `Build -> Build solution` (Ctrl + Shift + b for shortcut)

![](https://i.imgur.com/TYS27RX.png)

it should tell you where the file is outputted below with 

`========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========`

Though I recommend right clicking the `Solution` (on the right) -> `Open Folder in File Explorer`

![](https://i.imgur.com/enHj5ll.png)

Navigate through these folders, the ones in parenthesis being specific to your project. `bin -> debug -> netstandard2.0 -> (projectnamedfolder) -> (projectnamedfile).dll`
Place this file in `BepInEx->plugins` from the BepInEx folder from earlier.

Before we can launch the game and therefore our mod, we need to create a folder and store our Assetbundle file in it.
In the `BepInEx->Plugins` folder, create a folder named `TMEBundles` (this can be changed in the template code if necessary)
Open the folder `TMEBundles`, as we will be placing a file there.

Navigate to `Assets->AssetBundler` in your editor and locate the file we created earlier in the assetbundle sub-section 

![](https://i.imgur.com/iy4xIbs.png)

Right click the file and click `Show In Explorer` copy only the file with the custom name (Not the file named AssetBundler or any file that has .manifest as a file extension) This should be only `1 file` of the 4.
And paste it into the folder `TMEBundles` we made in `BepInEx->plugins`

You may now launch the game and view the weapon in the `Unit Creator`, you will notice you launch into the `simulation map` directly if you loaded correctly. 
This can be toggled in `Main.cs`.

## Notes about making changes, and features of TME

You can make as many changes at a time in the Editor as you want, however when you are done with the editor changes, you need to build the assetbundles each time in order to see the changes in game.

First you're going to need to build the assetbundles (by  `Assets -> Build AssetBundles`). 
From there you need to again copy and paste the file from  `Assets/AssetBundler` (when it is updated, this takes a few moments to happen) into `TMEBundles`

The assetbundle file is basically exporting your Editor changes so that the mod you made can import them. So this is a required process to load your changes into the game.

One of the main features `quickboot`, which is togglable in `Main.cs` by accessing `TME.quickboot`, this feature quickly boots past all of intro scenes directly into the flat simulation map, to aid load times. This is a script from MidnightCow that I adjusted to work for runtime environments like our mod! It is recommended that you disable quick-boot by setting the value to false when you decide to publish the mod to a place like our Thunderstore as its intended only for development of the mod.

Another feature, `hotbundles`, which is also toggable in `Main.cs` from `TME.hotbundles` makes it so you can keep the game open as you replace or update your Assetbundles. After replacing the file in `TMEBundles` while in game you can press `F9` and it will update the assets to have the changes. However, you will need to respawn units holding said objects, and this breaks the Unit Creator until you restart the game. It also recommended to set this value is set to false when you publish the final mod, as it is also a development/debug feature only meant for use during development.

# The End (of Part 1)!
And so, now you've gone from `Nothing -> Loading Custom Content! `

The next part will add the entirety of the game to your project to play with, and other useful things!
For the Next Part head [here](https://github.com/Arargd/TME/wiki/Part-2:-Content-Creation!)

If you have any questions, or need help feel free to ask on the [The TABS Mod Center](https://discord.gg/RUM5pKUe9K) discord. Thanks to BD & Terren for providing the sample asset, and for helping with some code issues.