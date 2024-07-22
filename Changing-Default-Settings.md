

This page will cover how to adjust one of my projects default configured settings. 

Due to the nature of datapacks, settings in my mods/datapacks can only be changed on a per world basis through a command, and not through a global config like most mods. This page will show you how to modify default settings values by editing a simple datapack that modifies settings values of my projects.

# 1. Download Defaults Datapack

First, we'll download the datapack that will be modifying the default settings. This datapack will basically inject new values into my projects without having to modify my original project files.

To save you the hastle of making a datapack, below you can download pre-made datapacks that modify default settings for each respective project. Click the one for the project you are modifying and download it.

- [Vanilla Refresh.zip](https://github.com/SpluoSplatus/Vanilla-Refresh/blob/main/defaults/defaults_vanilla_refresh.zip)
- [True Ending.zip](https://github.com/SpluoSplatus/Vanilla-Refresh/blob/main/defaults/defaults_vanilla_refresh.zip)

![image](https://github.com/user-attachments/assets/9d94db2b-54c8-4647-a02e-6342780ff87b)


# 2. Editing Values

Once you've downloaded one of the zips above, extract/unzip it. Once its been unzipped, click through the folder paths starting at `data` until you reach `default_settings.mcfunction`. This is where the settings values are stored.

Though it has a .mcfunction file type, this is a text file, meaning you can open it with any text editor tool. On windows you can right click it and select **Open with* or **Open** and then select the text editor app of your choice (like notepad or visual studio code)

Once opened, you'll see a bunch of value lines that end looking something like this `set something, something_settings 0`. That `0` value is what determines what the setting is set to. The values usually represent true or false (a 1 or a 0), but some settings have multiple options that aren't just true or false. 
- If editing Vanilla Refresh defaults, you can see what certain options equal in values ingame with Vanilla Refresh by using `/trigger gamerules` in chat. Otherwise, you'll likely just have to do trial and error by changing values.

# 3. Saving, Packaging, & Testing

Once you've finished making your changes to the default settings value file, make sure to save (Ctrl + s) and then close the file. 

Next, you'll be zipping/compressing back your zip with the newly edited values. Multi-select the entire `data` folder and the `pack.mcmeta` and then compress them into a zip. 
- On Windows: You can multi select by Shift clicking files, and zip by right clicking -> Send to -> Compress (zipped) folder

![image](https://github.com/user-attachments/assets/a0f941bf-b37c-48d1-8ee7-2cb10c45f2e5)


Finally, place this file in your mods folder, and you're newly configured values should be set to every new world you create.








