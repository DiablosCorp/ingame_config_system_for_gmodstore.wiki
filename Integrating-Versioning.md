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

This is because an Access Token* is required in order for the addon versions to be taken.
You need to [create an Access Token](https://www.gmodstore.com/settings/personal-access-tokens) with the _users:read_, _products:read_, _products-version:read_ abilities.

Then, I have not made a proper website to enter it and secure it (_I don't even know if I will do so at the moment_), so you would need to send me a private message on gmodstore with:
- your Access Token
- the addons ID you want me to add on the system (not the **Legacy IDs!**)

I will then add manually your data onto my system and the versioning system will work for your addons!

## In a few days

**Once my website is done with the V3 API**, you'll be able to put everything on the website instead of contacting me. Requirements will be:
- Your UserID (you can find this information in the _Settings tab_)
- An access token

You'll then be able to select which addons are being enabled / disabled for the versioning part.


_*Access Token is the new way to get data through the V3 API on gmodstore. Before the V3 came out, requirements were API Key._