The script should work by itself, without any issue considering the script is properly used by server owners.
Before creating an issue on GitHub, please read the errors you could have below to ensure it has not been managed yet.

### I have "Versioning is not enabled" on one of my addon

As a server owner, there is nothing you can do to avoid that. This is something the script creator needs to see.

### Some variables are disappearing when I change some other variables

Some variables can be seen only under condition. For example this could happen:

![condition example 1](https://diablosdev.com/gmod/gmodstore/addon/medias/cond_example_1.gif)

This is intentionally made because the script creator has decided to not require you to configure variables you will not use due to other variable values you have set.

### I have a script error when clicking on "Apply changes"

You can create a GitHub issue with the error you encounter. There are two possibilities:
- the error is due to the perfect gmodstore system which didn't consider a specific case for a variable
- the error is due to the script creator who badly configured the gmodstore configuration .lua file

I will make sure that none of these happen.

### I have a "Something is creating script error" message when changing a variable on the derma while not clicking on "Apply changes"

When changing a value on the derma, it is instantly changing the variable for the client, only for you. This is made for the Conditional variables to be shown/hidden instantly. If this happens (it shouldn't, though), consider this only happens for you as the variables values you changed are not networked to the server/other clients.

You can avoid changes at anytime - if you're closing the derma, the variables will be restored to their default value. 