# Arargd's TME Guide Part 2

In this guide I will be showing some very useful tools for content creation, as well as teaching creation of several types of content found in TABS. Included will be components that are vital for them, variables that are handy, and any other useful information.

Below are the resources that I will be using in this guide, I will explain why I use them and what their purpose is more in-depth later on in the guide.

**Resources used in this guide**
1. [AssetRipper](https://github.com/AssetRipper), for turning the TABS game into a UnityEditor project. Contains lots of useful references, and much more.
2. [UnityExplorer](https://github.com/sinai-dev/UnityExplorer), runtime version of the UnityEditor. Useful for seeing the effects of setting changes in real-time.


# Section 1: Using AssetRipper
AssetRipper is an essential when using this guide to create various things. 
1. To make custom units you'll need assets extracted from AssetRipper as units are dependent on them. 
2. AssetRipper will let you view/edit/duplicate every single asset/ability/map/clothing/weapon/unit in the Unity Editor directly.

These make AssetRipper a vital tool, and I will now show you how to use it and add the game's assets to your project.

Firstly, if you haven't please download AssetRipper from [here](https://github.com/AssetRipper/AssetRipper/releases/). Pick the latest version and the build relevant to your system. If for whatever reason the version you're using doesn't work you may download an older release or ask in their dedicated discord for help. 

Secondly, Extract the content into a folder where-ever you wish. Double click AssetRipper.exe and launch the program. 

You should see a list of settings, they may not be identical to mine as updates will change things around. The only setting we need to change is _Script Export Format_ from whatever setting it is on to **Dll Export Without Renaming** to look like what is shown below.


![image](https://user-images.githubusercontent.com/75949804/217094714-5aba43ee-e0b0-4f02-9917-b3a1455a7308.png)

The next step is to click File -> Open File


![image](https://user-images.githubusercontent.com/75949804/217095118-417422c7-5ebf-42d1-aef9-c9ec913efccb.png)


Then Navigate to your TABS Game directory and select `TotallyAccurateBattleSimulator.exe`
After doing so it will take a moment to setup before showing a screen like such: 


![image](https://user-images.githubusercontent.com/75949804/217095623-3bb2dc92-f7ca-4eef-977f-3b496034fb43.png)

From here you select `Export -> Export All Files` and select a directory you wish to export the files. Be warned this will be a massive export and will easily take up 20gb or so of space, and you will need to place it in a directory with enough room to support it. It will also the exporter a long time to export all of said assets. 

Once its finished exporting you need to navigate through the folders `TotallyAccurateBattleSimulator->ExportedProject->Assets`. We will be moving these to our mod's Unity Project. 

To get to your Mod Unity Project's folder you can open Unity Hub click the three dots next to your mod project and click `show in explorer` navigate through the folder that opens up, and then again into Assets. For me its `TABS Modding Essentials\Assets`, but it will be based on the name of your project. 

In the folder should be the folders you've made from this guide. (It may not looking exactly the same as mine). 


![image](https://user-images.githubusercontent.com/75949804/217098191-ced545f4-9f0d-4217-9fc0-c310627925be.png)

From here you can move the assets from `TotallyAccurateBattleSimulator->ExportedProject->Assets` (which look like this)


![image](https://user-images.githubusercontent.com/75949804/217098702-87fea302-c9e5-4a85-a4e7-518de233b9ff.png)

Into this folder `TABS Modding Essentials\Assets` (again name is based on what you named yours) with the other folders that look like this. 


![image](https://user-images.githubusercontent.com/75949804/217098191-ced545f4-9f0d-4217-9fc0-c310627925be.png)

This will likely take a while to load. If it asks to replace files, do so. Once it has finished you may open your mod's unity project. This will take some time to load as it takes in the large amount of assets it just gained.

Once the project is opened, open the `PrefabInstance` folder and select a prefab that has a weapon or something in it like the AA-12. If it has scripts active with values on the right with no compile errors or other issues. Then you have sucessfully imported the assets! 
![image](https://user-images.githubusercontent.com/75949804/217103392-e5f1f496-d80e-4575-a987-f069b81015a6.png)

This folder will contain all of our weapons, props, abilities, unit bases, and more. Feel free to explore the assets.

There are of course a few errors naturally in the exported assets, but for now we will only need to fix the materials by assigning working shaders. We export the project with dummy shaders to avoid having to deal with the broken decompiled shaders. This however leads to some colors being wrong or not working. 

First we will go to our Materials folder, select all of these red and blue materials at the very top. 
![image](https://i.imgur.com/wW5MkE7.png)

We will then go to our right pane with all 31 materials selected and click on the shader button, type in `standard` and select the option that says `Standard (Standard)`


![image](https://user-images.githubusercontent.com/75949804/217292391-8374443c-950c-4a2d-829e-64d2897f08f8.png)

Secondly we need to fix a specific material used throughout the project named `SimpleVertColor` and `SimpleVertColorUnit`. 
Typing in Simple into our search bar in the center will pop up 4 materials that we can all set shaders to fix. 

![image](https://user-images.githubusercontent.com/75949804/217293907-5a27e51c-6eca-4850-bb8f-84ae80f6ec2e.png)

We can select all 4 materials here and again set the shaders, however this time if we set them to Standard they would only be white. To fix this we set them to another shader navigated from `Particles -> Standard Surface` 

![image](https://user-images.githubusercontent.com/75949804/217294347-c4e36552-c322-4028-aa3c-a752923b4042.png)

The final step is that we want to set the settings of 4 materials we just set. By default they have their smoothness at `0.5`, but we need to set that back to `0` or else objects that use this material will be weirdly glossy.

![image](https://user-images.githubusercontent.com/75949804/217294990-76faa15c-14cf-4c17-a4a9-cef27c183bec.png)

Once we've done this, the result will be close not but not 1:1 to with the game's material. You will have to export the decompiled shader of SimpleVertexColor and others to get 1:1. There will be sections of specific shaders not properly functioning such as water that will very noticeably be different. You can use AssetRipper as a way to attempt to export properly decompiled shaders, however it doesn't work all of the time and could cause errors and such. For this reason we export with dummy shaders just to get a working result, however you can experiment and export decompiled shaders and replace the dummy ones to fill in those holes. Water and SimpleVertexColor for instance mostly work decompiled and will give you much better results than the dummy shaders.


The next section will go more in detail about how to utilize these new found assets to make your own custom unit with other custom items!

# Section 2: Content Creation in the Project

Now that you've exported all the assets over into your project. We can get to the real meat of making TABS mods. It's been a long journey, but this work lets you play with all of these assets quite easily. 

I suggest for starters before we get into making things that you allocate a folder for all of your modded assets. Using the exported assets created a boat load of folders and it will be confusing to find stuff if you don't have a good place. I personally will be using the TABSModdingEssentials folder, but feel free to make/rename or whatever you want to get a place to work with your own content. 


## **Sub-Section A: Finding Things**

To find things easiest, we will first merely use the database that contains a large portion of the game's assets. This is organized in a decent enough fashion that you can figure out naming schemes to search in our search bar. 

First we must navigate to the `Resources` folder, this will likely lag your project and take a while to load. Once it has loaded however, we can select `Landfall Unit Database` which should look like the below image on the right pane. 


![image](https://user-images.githubusercontent.com/75949804/217308419-762e32aa-b010-4715-884e-0379f637e6ef.png)


Here we can click the arrows and find all of our goody assets. I recommend selecting the `Landfall Unit Database`, pressing `Ctrl + D` (or mac equivalent) and duplicating it. I would then place this in your dedicated folder or another folder away from Resources so that you can access it without a long load time. 

This database is very useful for figuring out the naming schemes of things and finding things. For instance most weapons end in `Weapons_VB`. So if we type in `Weapons_VB` into our search bar (you can select the `In Assets` button if its not selected) you will see most if not all of the game's weapons. Visually seeing them in alphabetical order is the best way to sort through them, so I recommend once you know how things are named that you search for them. 

![image](https://user-images.githubusercontent.com/75949804/217308586-a2c6c618-bbb0-414b-a5bf-858735e23beb.png)



## **Sub-Section B: Making Units/Factions**

To begin content work, we will want to make our own custom units/factions. To do that we're going to want to duplicate an existing asset to make a base template to work from. First we will navigate to our `MonoBehaviour` folder which contains all of the units/factions in the game. This may take a minute to load as there are a lot in this folder. We're going to type in `Peasant` into our search bar, select the button that says "MonoBehaviour" (this limits the search to the `MonoBehaviour` folder be sure to set back to `In Assets` later), and finally we can select our Peasant unit asset.


While we have this asset selected we can press `Ctrl + D` (or MAC equivalent) to duplicate the asset and you will see a file called `Peasant 1`. We can now drag this new file into our modded content folder, or whichever you like. This will serve as our base for our units. I rename mine to TemplateUnit so that I know what this file is for. I also once again press `Ctrl + D` on my TemplateUnit to make a new duplicate unit that I actually want to use in my mod. Leaving TemplateUnit itself unchanged so that I may use it as a base reference later on. 

I name this unit whatever I want it to be called, for this example I just say CoolUnit and select it. You will see on the right pane a lot of options. First and most important we will want to change our names and ids for this unit, these can be accessed by clicking on the option named `Entity` with an arrow next to it. I will also click the one named `Guid`. In the new `Name` field I set the name I wish to be displayed. I also change the `ID` field to a completely new number or else it will cause big conflict issues. Be sure that the ID you set is not too large or will default to `2147483647` which is the max number available and will likely cause issues. 


![image](https://user-images.githubusercontent.com/75949804/217303947-6bc4911a-77f1-4234-9177-b7d4718d3304.png)

The rest is up to setting options. I won't include every possible option in this list, but rather a select few that are very important. This is mostly because there are a lot of unused, worthless, or rarely used options under the unitblueprint. 

Under `Entity` is `Sprite Icon` which will be your unit's Icon. You can select the dot on the right and change it to whichever icon you want, or even your own custom ones.

`Unit Base` has a prefab in which you can change to have a different Unit Base, be sure to look at the database to know what prefab to set.

`Right Weapon` and `Left Weapon` allow you to set the weapons based off of a prefab. Basically the Weapons_VB weapons we searched for, are placed here. As well as any custom weapon you may make.

`Holdining With Two Hands` is a checkbox when checked tells the unit to hold the `Right Weapon` object with both hands.

`Objects To Spawn As Children`, even though a weird name, is actually where abilities are placed. When clicked it has an option called `Size` you change this value to the number of Abilities you wish the unit to have. You will then get new `Element` options which allow you to select the ability prefab to use.

`Riders` has a `Size` option, lets you add an amount of riders. Certain unit bases such as the tank base has 3 rider slots and can have 3 riders. 

`Props_primary` contains all of our Unit's props/clothing. Using the peasant template we duplicated we have the peasant's clothing already set here, and can be changed to whatever props we like.


Once we've set all the settings we want to set on our Unit we will now do a similar process and create a faction for the unit to be in.

Navigate to `MonoBehaviour` search `Tribal`, click the `MonoBehaviour` button so its local to this folder. 

 
![image](https://user-images.githubusercontent.com/75949804/217316466-5d906e01-cdc7-4657-8ebd-c3cf08783fd9.png)


Create a duplicate, drag it back to our modded folder. Rename the file. Click `Entity` and `Guid` under it. Set our `Name` to the name we want. Change the `Id` to a custom one. Also change `Mod Id` to `-2` This is the same basic process that can be applied to pretty much every asset in game, such as units, factions, weapons, abilities, and more. 

The Options unique to the Faction asset is that we can change our `Faction Color` at the bottom and, by clicking `Units` we can assign what Units are in the faction. I set my `Size` to 1 for my custom unit and set `Element 0` to it. 

![image](https://user-images.githubusercontent.com/75949804/217319272-a6b5bd76-1022-4af7-9565-4eee3a0eeed1.png)


From here we want to make sure both your Units and Faction you made have an assetbundle marked at the bottom. 


![image](https://user-images.githubusercontent.com/75949804/217317712-5876b582-b5fb-4ba3-b10f-2d69701072bf.png)

We can from here go to `Assets->Build AssetBundles`.

You may notice it taking a while to build and a much larger assetbundle file. When working with these extracted assets, anything they reference can quickly become part of your bundle unnecessarily. You will want to make duplicates of any vanilla assets you use, and on things such as Weapons for instance you want to make sure you set any Faction to either your own modded ones or to `None` to avoid unnecessarily bundling base-game assets.

![image](https://user-images.githubusercontent.com/75949804/217320044-964372c8-dc6b-4fa4-ae51-c0df6db5d6ac.png)

It is also important to note, that although unlikely, I would not advise distributing any vanilla assets even in your bundles as Landfall could potentially take legal action against you. This is why I made a guide for ripping your own assets rather than me giving you a project with all of them in it. 

Once you've built your AssetBundles however you want to drag them to your `TMEBundles` folder in `BepInEx->Plugins` like you did in Part 1. 
Now when you launch the game with your mod you will see your custom faction and unit in your faction list. 

Congratulations you're now able to make your own custom unit/factions. You can even apply the same basic fundamentals to most everything in the project such as weapons, abilities, and more. By duplicating, setting their name and id, and adding them to units or merely bundling them independently. 


## **Sub-Section C: Useful Settings**

This section will be eventually set with a list of useful settings similar to that provided for the Making Units/Factions section, but most objects you will work with. For now, I recommend you look at the existing assets and figure out how they're laid out and duplicate them to make your own content. This is basically what the more advanced modders do anyways, but a general guide of whats useful will be added here at some point. 

# Section 3: Using UnityExplorer

UnityExplorer is helpful for multiple developer reasons, but we will be focusing on its ability to make quick changes to our custom content. By utilizing this we can figure out what settings to put on our weapons much faster. 

First we need to download UnityExplorer from [here](https://github.com/sinai-dev/UnityExplorer/releases/). You will notice a load of options, but we want the one named `UnityExplorer.BepInEx5.Mono.zip` as its for BepInEx 5, which is what we use in TABS. Open the zip and each folder until you come across 2 .dll files. We want to place these in our game's directory under `Totally Accurate Battle Simulator\BepInEx\plugins` as if it were a mod. 

When we launch the game we should get several menus like such 

![image](https://user-images.githubusercontent.com/75949804/217326525-8307a33e-ba39-4019-aec7-d15fc0a7745a.png)

To use these menus I recommend pressing ESC while in-game (bringing the settings menu up) to avoid placing and moving the camera around constantly. 

Now navigate on the Object Explorer tab and click `Object Search` button, from here search in the name of the weapon we want (this is the same name as the one in your Unity Project), for me its DarkKingSword. Firstly, I avoid the ones that have (Clone) in the name as these wont work. Once I find the one without it I then select the one that has `UnityEngine.GameObject` as its parenthesis. 


![image](https://user-images.githubusercontent.com/75949804/217328915-a63cb4a1-91ec-46de-90eb-ed58c9f07f64.png)


It opens up a new menu `Inspector` with the DarkKingSword selected. For this example I merely changed the Scale option to 5 5 5. 

![image](https://user-images.githubusercontent.com/75949804/217329081-c6057bf0-eb44-4820-8973-047d77d12228.png)

I then press `F7` to minimize UnityExplorer, and spawn a unit that uses the DarkKingSword. The size is now 5x larger. 

![image](https://user-images.githubusercontent.com/75949804/217329355-f1fcd917-5d57-4a3e-bbe7-116852a8d3f5.png)

If I press F7 and change the scale back to 1.2 1.2 1.2, I will then need to respawn the unit and the weapon scales back to that size.
In that same menu if I select the script `CollisionWeapon`

![image](https://user-images.githubusercontent.com/75949804/217330041-197e35df-e034-48ca-8e39-99fa7fed5e3f.png)

It will pop up a menu of all the options under the script. If I change the `damage` float from 300 to 1000 and click `Apply` the weapon will now do 1000 damage on hit instead of 300.

![image](https://user-images.githubusercontent.com/75949804/217330414-6b11dccf-ef10-4052-ae30-3f25a6ea1e86.png)

If you look in your project at your custom weapon, you will see a similar script called `Collision Weapon` and it will have similar values. When modding you can search your weapon using UnityExplorer change the values and see the changes on the weapon instantly. You will however once you have found the values you like have to set them again on the weapon in your project. Basically UnityExplorer doesn't save any of these settings and they will be erased when the game is launched again. So if I wanted to see how well different balances or damages or sizes worked in-game, this is a way to do so quickly, but be sure to actually set them in the Unity Project. 

UnityExplorer also has many other uses to understanding how the game runs, and more. Feel free to explore all the things you can edit. 

# The End (of Part 2)
Part 3 can be found [here](https://github.com/Arargd/TME/wiki/Part-3:-Custom-Scripting!) and will cover custom scripting!


If you have any questions, or need help feel free to ask on the [The TABS Mod Center](https://discord.gg/RUM5pKUe9K) discord. Thanks to BD & Terren for providing the sample asset, and for helping with some code issues.
