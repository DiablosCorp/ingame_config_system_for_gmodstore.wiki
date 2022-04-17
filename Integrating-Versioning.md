## How the versioning works

As you may have seen, a versioning system is included with this script.
The way it works is that there is a **php script executed every hour** (_using cron_), which is updating [this page](https://diablosdev.com/gmod/gmodstore/versioning/addon_versions.json).
Then, when starting a gmod server, a request is made to retrieve the JSON content from that file.
People would then be able to go on their gmodstore panel, click on the addon they want to get data from, and see if their addon is updated.
If the addon is outdated, then this would appear:

![outdated addon image](https://diablosdev.com/gmod/gmodstore/addon/medias/outdated_addon.jpg)

Server owners will also be able to access to the gmodstore addon to get more information.
**Note:** _the last version written is also the version taken from the Stable branch on gmodstore._


## How to integrate my addon to the versioning system

By default, even when configuring your addon, this would appear when going to your addon:

![unversioned addon image](https://diablosdev.com/gmod/gmodstore/addon/medias/unversioned_addon.jpg)

This is because a API key is required in order for the addon versions to be taken.
You need to create a API key by going [here](https://www.gmodstore.com/settings/apikeys), with the permission to "_Read addons_".

Then, I have not made a proper website to enter it and secure it (_I don't even know if I will do so at the moment_), so you would need to send me a private message on gmodstore with:
- your API key
- the addons ID you want me to add on the system

I will then add your API key onto my system and the versioning system will work for your addons!