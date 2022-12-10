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

We're going to navigate to `Projects` in our Unity Hub (on the left hand side), from here you should see a `blue button` on the right that says `new`, and a `dropdown arrow` to its right. Click the dropdown arrow and select the version you downloaded for **TABS** if it exists.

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

Open the packages folder, and then right click the manifest.json file and edit with notepad/equivalent text editor. Copy and paste `"com.passivepicasso.thunderkit":"https://github.com/PassivePicasso/ThunderKit.git",` to the top-line of the editor

![](https://i.imgur.com/0OSkkSa.png)

Save the file, and click back onto Unity (it should start loading thunderkit in)
You should get a ThunderKit window to pop up, select the ThunderKit settings on the left side and click browse

![](https://i.imgur.com/Qumfo8I.png)

Navigate to the TABS game folder with the TABS .exe file again. I recommend opening the location via steam and then pasting it into the top bar to navigate it the fastest. Select `TotallyAccurateBattleSimulator.exe` and click `Open`. The program should fill out the details, and if for whatever reason it doesn't you can fill out the details manually.

Next you want to click `Import`

![](https://i.imgur.com/uuUMf1K.png)

Now the project will begin loading all of the required files and you will have TABS code directly in the editor project!
If you encounter any errors with duplicate files, something along the lines of "there are multiple precompiled assemblies" you may want to reinstall **TABS** to erase any weird files that got moved around. Now personally I got an error with `Cinemachine` however it didn't affect anything and so you can safely ignore it.

If it works as intended when you right click in the bottom bar (like we did earlier), and click create, you should see a boat load of new menus.

![](https://i.imgur.com/RntVK4P.png)


## **Sub-Section B: Playing with some samples**

In this section I'll be very quickly glossing over importing the samples and looking at them, I will be doing a more in-depth portion later in the guide
(And for right now its just the one sword, I will add more as I learn and add more things to the guide) (Thanks BD for providing the sword)

First you're going to want to download #part1-info's zip file if you haven't. Inside of it is a file called `crusadersword-TME.unitypackage`, you should be able to double click it while your project is open, and it will show an option to import the asset. It will create several folder paths for storing the sample. 

Navigate to `Assets->TABSModdingEssentials->Samples->Prefabs` and open `CrusaderSword`

From here you should see all of the scripts and settings associated with the sword. This is the heart of the content and of the modding this way.

if you select `CrusaderSword` you should see `MeleeWeapon` this is one of the main scripts used for editing the melee weapon. Feel free to poke around and look at the settings for this sample object. I recommend not changing anything on this sample asset, and later creating a duplicate of it first. (If you ever mess it up you can delete it and re-import) I will go more in-depth on this process later on. For now feel free to see whats possible.

![](https://i.imgur.com/tFzOTDk.png)

## **Sub-Section C: AssetBundles**

AssetBundles are Unity's way of exporting assets out of the Unity Editor, and importing assets into the game. First we need to setup the export portion from within our project, and later I'll give you some code that will automatically import and sort the assets into the game.

First we're going to want to make a folder for our AssetBundles to be exported in. This folder is specific to a script I'm going to give, so please create "AssetBundler" in Assets. This is done by right clicking `Assets` and clicking create->Folder, then name it `AssetBundler` exactly.

![](https://i.imgur.com/Wze8nJK.png)

Now we're going to import and get the script that actually doing the assetbundling! I recommend placing this script in the folder where you intend to make all of your scripts. For me I'm going to place it into TABSModdingEssentials.

Right click the folder you're going to do so with and click show in explorer (this will pop up the location of the folder, be sure to open the folder itself)

Next place the file you downloaded from this repo inside of the folder `Editor` called `Bundler.cs` into the folder you just opened up from your project.

Now due to the way we're loading the game's code we're going to need to add an extra item to make the code pop-up in our editor
Right click into the folder where you just placed that script, and click `create->Assembly Definition` and then name it whatever you want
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
