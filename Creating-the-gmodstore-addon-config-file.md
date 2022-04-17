# Starting

To integrate your addon on the system, we would need to add a new .lua config file.

First, you need to create a folder called **gmodstore** inside the lua/folder of your addon. Therefore you would need to create a .lua file with a unique name (for example gmodstore_XYZT_config.lua with XYZT the ID of the addon). This file will contain all the data (variables with tips, default values etc).

**Note:** please keep your original config file server owners would configure manually, as if this system didn't exist. There will be "two" different configuration files:
- your "default" configuration file we always have
- your "gmodstore" configuration file we will configure


We'll see each point one by one but if you want a full and boring example, you can take a look at this file with almost every feature in it: **[HERE](https://github.com/DiablosCorp/the_perfect_gmodstore_system/wiki/EXAMPLE:-training-addon-configuration-for-gmodstore)**.

# File syntax

The file should first have:

```lua
local ADDON = gmodstore:CreateAddon()
```

This will create a proper table you'll fill with your data. Then, you would need a few parameters.

```lua
ADDON.Name = "Radar System"
```

This is the name of the addon. This will be written on the left part of the gmodstore panel.

```lua
ADDON.ID   = "3660"
```

This is the gmodstore ID. This can be found on the addon dashboard with the URL. **This is really important as this should be unique and useful for the versioning system and URL page**.

```lua
ADDON.Version = "1.1.1"
```

This is the version of your addon at the time you're posting it. This value is used to make some calculations with a PHP script and therefore make the customer able to see if he has the latest version ("Stable" version in the Versions tab).

You can consider using a file string replacement to not change it everytime you post an update - please read [this](https://www.gmodstore.com/help/developers/topics/file-string-replacements) carefully.
Therefore the line above can be changed to:

```lua
ADDON.Version = "{{ script_version_name }}"
```

and it will be fine for everyone (if you only manage Stable versions).

```lua
ADDON.GlobalTable = Diablos
```

This is the table which will be affected by your value: if you have a variable "_Test_" and you put the table Diablos, then you will _probably_ retrieve your value in Diablos.Test

```lua
ADDON.Variables = {
	-- ....... THIS WILL BE FILLED
}
```

This is the list of variables you would need to fill, which will be the _boring_ part of your work.


```lua
ADDON.Categories = {
	-- ....... THIS WILL BE FILLED
}
```


This is a list to put your variables into categories and then have a proper order. **This is optional if you don't want your addons to be sorted.**

```lua
gmodstore:AddAddon(ADDON)
```


At the real end of the file, you need to send your data to this function in order to create the addon.

# Disable gmodstore integration

If you want to disable the gmodstore integration at any time on your script, you can add a **ADDON.Disabled = true** somewhere in the file (before the AddAddon call, obviously). The addon will not be added in the gmodstore tables, and it will not be visible in the gmodstore panel. Variables values will not be affected by the values the server owners set them to when a module is disabled. **Only your own configuration file will be relevant for variable values.**
This could be useful in a major case where you're harassed by errors on your script and you no more want to manage the gmodstore part, but not removing the file if you want to re-enable it later.


***


We have a proper file structure, but now we would need to fill the Variables table!
Let's do so in the next part of the tutorial.