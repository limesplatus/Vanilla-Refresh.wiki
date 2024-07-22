

This page will cover how to adjust one of my projects default configured settings. 

Due to the nature of datapacks, settings in my mods/datapacks can only be changed on a per world basis through a command, and not through a global config like most mods. This page will show you how to modify default settings values by editing a simple datapack that modifies settings values of my projects.

# 1. Download Defaults Datapack

First, we'll download the datapack that will be modifying the default settings. This datapack will basically inject new values into my projects without having to modify my original project files.

To save you the hastle of making a datapack, below you can download pre-made datapacks that modify default settings for each respective project. Click the one for the project you are modifying and download it.

- [Vanilla Refresh.zip](https://github.com/SpluoSplatus/Vanilla-Refresh/blob/main/defaults/defaults_vanilla_refresh.zip)
- [True Ending.zip](https://github.com/SpluoSplatus/Vanilla-Refresh/blob/main/defaults/defaults_vanilla_refresh.zip)

![image](https://github.com/user-attachments/assets/125067ba-4a05-463e-8efd-809dc8d3be3e)


# 2. Editing Values

Once you've downloaded one of the zips above, extract/unzip it. Once its been unzipped, click through the folder paths starting at `data` until you reach `default_settings.mcfunction`

Though it has a .mcfunction file type, this is a text file, meaning you can open it with any text editor tool. On windows you can right click it and select *open with* or *open* and then select the app of your choice (like notepad or visual studio code)

Values are usually either true or false, a 1 or a 0, but some settings have multiple options that aren't just true or false. If editing Vanilla Refresh defaults, you can see what certain options equal in values ingame with Vanilla Refresh by using `/trigger gamerules` in chat. Otherwise, you'll likely just have to do trial and error.







