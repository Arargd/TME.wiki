# Arargd's TME Guide Part 2 **((WIP!!!))**

In this guide I will be showing some very useful tools for content creation, as well as teaching creation of several types of content found in TABS. Included will be components that are vital for them, variables that are handy, and any other useful information.

Below are the resources that I will be using in this guide, I will explain why I use them and what their purpose is more in-depth later on in the guide.

**Resources used in this guide**
1. UnityExplorer, runtime version of the UnityEditor. Useful for seeing the effects of setting changes in real-time.
2. [AssetRipper](https://github.com/AssetRipper), for turning the TABS game into a UnityEditor project. Contains lots of useful references, and much more.

# Section 1: Using UnityExplorer

# Section 2: Using AssetRipper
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
https://i.imgur.com/wW5MkE7.png

 The next section will go more in detail about how to utilize these new found assets to make your own custom unit with other custom items!

# Section 3: Content Creation in the Project

Now that you've exported all the assets over into your project. We can get to the real meat of making TABS mods. It's been a long journey, but this work lets you play with all of these assets quite easily. 

## **Sub-Section A: Making Units/Factions**

To begin with, we will want to make our own custom units/factions