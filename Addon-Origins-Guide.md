<p align="center">
    <img width="1023" src="https://github.com/FlamingTaco113/origins-datapack/assets/164125083/d55d99f0-ebb9-46b7-83bf-f5b987ba91ce" alt="origins_datapack_wiki_logo_no_top">

In versions v1.1.8+, Addon Origins are now available to add into the game

This page will act as a guide and resource on how to create and properly implement addon origins into the game

# GETTING STARTED
Linked below is a template addon pack which you will need to download.\
**CLICK [HERE]() TO DOWNLOAD TEMPLATE ADDON PACK**\
\
While not required, it is **highly** recommended that you download Microsoft's Visual Studio Code in order to manage your files.

# DOWNLOADED TEMPLATE
Once downloaded, you will need to unzip the file to begin editing it.
Once opened, you will see this file structure:

```
origins-addon-pack-v1.1.8/
├── pack.mcmeta
├── pack.png
└── data/
    └── origins_addon_originname/
        ├── advancement/
        │   └── origins/
        │       └── originname.json
        └── function/
            ├── reset_origin.mcfunction
            ├── choose_origin/
            │   ├── check_picked.mcfunction
            │   ├── enable_picks.mcfunction
            │   └── set_origin.mcfunction
            ├── origins/
            │   └── addon_origin_code/
            │       └── base.mcfunction
            ├── player/
            │   ├── as_player.mcfunction
            │   └── player_technical.mcfunction
            └── technical/
                ├── list.mcfunction
                ├── load.mcfunction
                └── tick.mcfunction
```
# IMPORTANT
While working, replace every instance  of `originname` with the namespace of your origin, while replacing `<ADDON ORIGIN DISPLAY NAME>` with the display name of your origin, for example, if you had an origin called Flying Creeper:
```
originname --> flying_creeper
```
```
<ADDON ORIGIN DISPLAY NAME> --> Flying Creeper
```
This not only applies to lines of code, but also folders and files such as `originname.json` found in the advancements folder and even the `origins_addon_originname` folder.\
Using our Flying Creeper example from earlier:
```
originname.json --> flying_creeper.json
```
```
origins_addon_originname --> origins_addon_flying_creeper
```
**NOTE: WE WILL BE USING THE CUSTOM ORIGIN NAME FLYING CREEPER AS OUR EXAMPLE FOR THIS TUTORIAL**

Now lets explain what each of these files do, and what you need to do to get your custom origin to work

# ADVANCEMENT
Going to
```
origins-addon-pack-v1.1.8/
└── data/
    └── origins_addon_originname/
        └── advancement/
            └── origins/
                └── originname.json
```
we will begin by writing our root advancement for our custom origin. This is the advancement granted to specific origins upon choosing their Origin on the Origins pick screen.

<p align="center">
    <img width="100" src="https://github.com/user-attachments/assets/e81a9885-6325-49ee-af85-6a0048610d6e" alt="reference_advancement">
</p>
<p align="center"><b>
Origins Root advancement along with the root Dwarf Origin advancement 
</p>

Opening, the JSON file, you will be met with this:
```
{
    "display": {
        "title": {
            "text": "<ADDON ORIGIN DISPLAY NAME>"
        },
        "description": {
            "text": "Add a description for your addon origin here!"
        },
        "icon": {
            "id": "minecraft:barrier"
        },
        "frame": "task",
        "show_toast": true,
        "announce_to_chat": true,
        "hidden": false
    },
    "criteria": {
        "c1": {
            "trigger": "minecraft:impossible"
        }
    },
    "parent": "origins:origins/root"
}
```
Here, we see our first instance of <ADDON ORIGIN DISPLAY NAME>, which you will replace.
```
"text": "<ADDON ORIGIN DISPLAY NAME>" --> "text": "Flying Creeper"
```
Changing the icon is also simple, just by making it any Minecraft item in the game, for this example:
```
"id": "minecraft:barrier" --> "id": "minecraft:creeper_head"
```
The rest is pretty self explanatory, for example, replace the description with a description of your Origin, or if you want to be like the original data pack, a mysterious comparison!\
This is what our file looks like once complete!
```
{
    "display": {
        "title": {
            "text": "Flying Creeper"
        },
        "description": {
            "text": "KaBoom!"
        },
        "icon": {
            "id": "minecraft:creeper_head"
        },
        "frame": "task",
        "show_toast": true,
        "announce_to_chat": true,
        "hidden": false
    },
    "criteria": {
        "c1": {
            "trigger": "minecraft:impossible"
        }
    },
    "parent": "origins:origins/root"
}
```
**NOTE: For more complex origins, you may want to use custom advancements to trigger certain functions. These go directly into the advancements folder**
```
origins-addon-pack-v1.1.8/
└── data/
    └── origins_addon_originname/
        └── advancement/
```