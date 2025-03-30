

This page will cover how to adjust one of my projects default configured settings. 

Supports: True Ending, Vanilla Refresh, and Spellbound Weapons

Due to the nature of datapacks, settings in my mods/datapacks can only be changed on a per world basis through a command, and not through a global config like most mods. This page will show you how to modify default settings values by editing a simple mod that modifies settings values of my projects.

Need help? [Ask me on my Discord Server!](https://discord.gg/SyEGYGr5BF)

# 1. Download Defaults Mod File

Below, download the pre-made mod for your Minecraft version

This mod will basically inject new values into my projects without having to modify the original project files.


## - Download: [1.21.5+ Defaults.jar](https://github.com/SpluoSplatus/Vanilla-Refresh/blob/main/defaults/1.21.5+/ls_defaults.zip)
## - Download: [1.20.5-1.21.4+ Defaults.jar](https://github.com/SpluoSplatus/Vanilla-Refresh/blob/main/defaults/1.20.5_1.21%2B/ls_defaults.zip)
## - Download: [1.20.2-1.20.4 Defaults.jar](https://github.com/SpluoSplatus/Vanilla-Refresh/blob/main/defaults/1.20.2-1.20.4/ls_defaults.zip)
## - Download: [1.18-1.20.1 Defaults.jar](https://github.com/SpluoSplatus/Vanilla-Refresh/blob/main/defaults/1.20.1-below/ls_defaults.zip)

![image](https://github.com/user-attachments/assets/9d94db2b-54c8-4647-a02e-6342780ff87b)


# 2. Editing Values

Once you've downloaded the mod file zip, extract/unzip it. Once its been unzipped, go to `data/ls_defaults/function/defaults/` and find `[project].mcfunction`. This is where the settings values are stored.

> [project].mcfunction

This .mcfunction file is a text file: you can open it with any text editor tool. 
- **On windows:** You can right click it and select **Open with** or **Open** and then select the text editor app of your choice (like notepad or visual studio code)

Once opened, you'll see a bunch of value lines that end looking something like this: `set something something_settings 0` or `something set value 0`. That `0` value at the end is what determines what the setting is set to, and the value you want to change. The values usually represent true or false (a 1 or a 0), but some settings have multiple options that aren't just true or false. 
- If editing Vanilla Refresh defaults, you can see what certain options equal in values ingame with Vanilla Refresh by using `/trigger gamerules` in chat. Otherwise, you'll likely just have to do trial and error by changing values.

# 3. Saving, Packaging, & Testing

Once you've finished making your changes to the default settings value file, make sure to save (Ctrl + s) and then close the file. 

Next, you'll be compressing your edited files into a zip. Multi-select the entire `data` folder, `pack.mcmeta` and other meta data folder/files and then compress them into a zip. Then, rename the file extension to .jar
- **On Windows:** You can multi select by Shift clicking files, and zip those files by right clicking -> Send to -> Compress (zipped) folder. If you don’t have file extension editing enabled, you can enable it in **View** at the top

![image](https://github.com/user-attachments/assets/e3a2c93d-eaa5-4942-8a10-96a02a642a5c)


Finally, with the .zip renamed to .jar, place this file in your mods folder, and your newly configured values should be set to every new world you create.








