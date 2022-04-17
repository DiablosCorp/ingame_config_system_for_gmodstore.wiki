# Variables

## How it works

The global idea is that all your variables will be put into the ADDON.Variables table. However, you need to be careful with the way you're writing stuff. Don't hesitate to save your file and take a look at your server console: you could miss a comma.

```lua
ADDON.Variables = {
	["LoveDiablos"] = {Default = true, Tip = "Choose if you love Diablos"},
}
```

This is a really basic example; this isn't that complicated to understand:
First, the key ("LoveDiablos") is the name of your variables. You need to put it simple, without any space/special character. Since the ADDON.GlobalTable value is set to Diablos, then this value could be retrieved by looking for _Diablos.LoveDiablos_. Then, you have some interesting data:

- Default: this is the default value of the variable. This is needed because this is used for the algorithm to recognize the type of the variable: if default is set to false, then the code knows you are waiting for a boolean. I know that in Lua you can mix types because this is a shitty language but if we keep it straight a variable is made for one type of variable.
- Tip: this is a tip text which will be shown if you hover the label "_Language_" on the gmodstore panel. This is made for the server owner **to replace comments** on a basic .lua file so the server owner can read everything in-game.*

Tip example:

![tip image](https://diablosdev.com/gmod/gmodstore/addon/medias/tips.jpg)

*this tip can be multi-language, if you consider it being a table. Basically, instead of having:*

```lua
Tip = "Choose if you love Diablos"
```
you could have:

```lua
Tip = {
	["en"] = "Choose if you love Diablos",
	["fr"] = "Choisissez si vous aimez Diablos"
}
```
This way, if the server owner is french, he will have a different text. If you don't support a language, the default one would obviously be english.

If you want to have more information regarding ISO code, please click [here](https://github.com/DiablosCorp/the_perfect_gmodstore_system/wiki/Supported-languages).

That's all! A variable called LoveDiablos which is a boolean will be created on the gmodstore panel. This doesn't have any kind of feature but the variable is here!

Now, I would assume you have a lot of questions: how to manage text/table/complex structure etc. We'll see them each by each.

## Basic Features

### Number values

For number values, you are able to put two more values in your variables. Those are:
- MinRange: the minimum number
- MaxRange: the maximum number

you would be sure the server owner can't set a number which is not in the bounds. You can for sure set only one of them.

Default values, if unset for number, are:
- MinRange: 0
- MaxRange: 4294967295 (2^32-1)

So if you want a negative number to enter it, you'll be forced to set them!

### String values

Nothing specific to say. You just need to write the Default value for that variable to be considered as a string, and it is ready to go!

### Color values

Color values are self-explanatory. You can open a basic color palette to choose your color, or write your values directly in the number wangs.

![color image](https://diablosdev.com/gmod/gmodstore/addon/medias/color.jpg)

To create a color variable, just put a Color() element as the Default parameter for the variable.
**Note:** there is a parameter called ShowAlpha (set to true by default). If you do a ShowAlpha = false, then you won't be able to change the Alpha parameter. In this case the default alpha parameter would be 255.


### Vector values

Vector values are a basic but interesting type of variable. Let's suppose you would want the server owners to choose a vehicle position. 

![vector image](https://diablosdev.com/gmod/gmodstore/addon/medias/vector.jpg)

You have the choice to enter the vector values in the number wang, or just opening a "vector view".

![vector view image](https://diablosdev.com/gmod/gmodstore/addon/medias/vector_view.jpg)

The vector view is basically a camera where you can use shortcuts (WASD, CTRL, SPACE, etc.) to move alongside the map. Then, you can click on the "Update values" button to set the values depending on where you were when clicking on that button.
If you want to be more precise when choosing the exact position, you are also able to turn the angles by changing the values at the bottom of the frame.

This would lead in something like this (_sorry, we don't see the bottom of the view frame_):

![vector demo example](https://diablosdev.com/gmod/gmodstore/addon/medias/vector_demo.gif)


### Angle values

Angle values work almost the same way than vector. This time we can suppose you would want the server owners to choose a vehicle angle. 

![angle image](https://diablosdev.com/gmod/gmodstore/addon/medias/angle.jpg)

You are still able to write literal values, or open a "angle view".

![angle view image](https://diablosdev.com/gmod/gmodstore/addon/medias/angle_view.jpg)

This angle works the same way, excepting that the shortcuts would change the angle value. You are able to change the Vector to place yourself in a right context by changing the values at the bottom of the frame (litterally the reverse of a vector view).

### Table values

Let's suppose you want a value which is a table, from a list of admin groups to a complex structure based on MySQL data.
We need to make the difference between two cases: the case where you have a simple table as `{"Hello", "You"}` and a complex structure as `{host = {lol = {.....}}}`. A simple table can be used with a simple dropdown whereas a complex structure would need a more complex system.

#### Simple dropdown

A simple dropdown would be created once you put in your variable the **Elements** parameter.
This one could be, for example,

```lua
["Language"] = {Tip = "Choose the language of the addon", Default = "English", Elements = {"English", "French"}}
```
here, you obviously have a list of quick values which are language names and the server owner has to choose one of them with a simple dropdown.
Elements parameter could contain **your own values**, as well as specific constants (for some enumerations, jobs, etc.). Exhaustive list will be below.

Dropdowns can have different features: being in a single select or multi-select mode.
This will depends on the **SingleRange** value.

###### Single select

A single select dropdown is the automatic type of dropdown. This means you are only able to choose one value: a language, for example, should be in a single select mode. You have no parameter to write for the variable - well, you could write **SingleRange = true**, but SingleRange is by default set to true anyway.

![single select dropdown image](https://diablosdev.com/gmod/gmodstore/addon/medias/dropdown_one_selection.jpg)

**Note:** when doing a single select dropdown, please note that the default value needs to be a value from the Elements table, and not a table with one element in it, unlike a multi select dropdown.

###### Multi select

A multi select dropdown is a dropdown where you're able to choose a lot of variables. This is for example choosing admin groups: you can set admin and superadmin and creator and what you want. To make server owners can choose more than one value, add the **SingleRange = true** value.

![multi select dropdown image](https://diablosdev.com/gmod/gmodstore/addon/medias/dropdown_multi_selection.jpg)

###### Free-writing dropdown

A free-writing dropdown is a dropdown that server owners need to fill. For example, a table of models you would want to blacklist.
There is a ComboBox at the top of the container, and a DTextEntry at the bottom for the server owner to type in what he needs to type.

![free writing dropdown image 1](https://diablosdev.com/gmod/gmodstore/addon/medias/dropdown_free_writing_1.jpg)

This will then write everything separated by ;

![free writing dropdown image 2](https://diablosdev.com/gmod/gmodstore/addon/medias/dropdown_free_writing_2.jpg)

###### O1 Table

You could also want your variable to be a O1 Table, especially for multi select tables. This means that instead of having:

```lua
Diablos.BlocklistedModels = { 
    "models/error.mdl", 
    "models/myself.mdl" 
},
```

you would have:

```lua
Diablos.BlocklistedModels = { 
    ["models/error.mdl"] = true, 
    ["models/myself.mdl"] = true 
},
```

This can be done by adding the parameter **O1Table = true**, to your variable.
Note: you should not touch the Elements table, nor the Default one. It means that no matter the O1Table value (which is false by default), Default would remain `{"models/error.mdl", "models/myself.mdl"}` in the variable, and will be converted into a O1 Table automatically.

#### Complex structure

If you want a complex structure, let's suppose a table for MySQL data with this kind of information:

```lua
{
["host"] = "diablos.famoushost.example",
["username"] = "diablosusername",
["password"] = "Thepassword",
["database"] = "gmod",
["port"] = 3306,
}
```

Then, you will not create 4 variables for each data since this is the same table. You'll need to create a complex structure.

Here, you have four variables with their default values (you are forced to put the default values to recognize the type of variable).
In a complex structure, you could potentially create more than one occurence which could mean that when creating one occurence the subvariables will be filled with the Default values. Nevertheless, default values for variables are here for the type and when creating occurence but it doesn't mean it will create four variables with those default values. If you want to do so, the code look like:

```lua
["MySQLData"] = {Tip = "MySQL data parameters", OneOccurence = true, Structure = {
    ["host"] = {Default = "diadia.mysql.db"},
    ["username"] = {Default = "diablosdb"},
    ["password"] = {Default = "Thepassword"},
    ["database"] = {Default = "diadia.mysql.db"},
    ["port"] = {Default = 3306},
}, Default = {
    {
        host = "diadia.mysql.db",
        username = "diablosdb",
        password = "Thepassword",
        database = "diadia.mysql.db",
    }
  }
},
```

Here, the Default parameter **needs to be a table of tables**: in fact, you could have more than one occurence in the Default parameter so you could want a few occurences, which would represent tables.

##### One occurence structure

A structure could contain only one occurence: MySQLData variable, for example, only needs one occurence. It can be accessed through Diablos.MySQLData and then you can get the host with Diablos.MySQLData.host.

To do so, you need to add the **OneOccurence = true** parameter which will not create a "Add occurence" button on the gmodstore structure frame.

![one occurence structure ](https://diablosdev.com/gmod/gmodstore/addon/medias/structure_one_occurence.jpg)

##### Multi occurences structure

Let's say you want to create a system with xp and health depending on the xp. The structure looks like:

```lua
["XPWithHealth"] = {Tip = "", Structure = {
    ["timeduration"] = {Default = 5},
    ["xp"] = {Default = 10},
}, Default = {
    {timeduration = 5, xp = 10},
    {timeduration = 8, xp = 15},
    {timeduration = 10, xp = 20},
    {timeduration = 15, xp = 30},
  }
},
```

This will look like this. You have two subvariables, and the Default table is filled with a few tables (a few occurences) with their respective xp and health. This will generate a proper frame with 4 occurences.
You can access to the second XP table with Diablos.XPWithHealth[2].

![multi occurences structure](https://diablosdev.com/gmod/gmodstore/addon/medias/structure_multi_occurence.jpg)


##### Non-indexed structure

At the moment this is written, you can't create a structure with keys to access data instead of sequential numbers. In the example above, you use Diablos.XPWithHealth[2]. It means you can't generate a proper structure to then use it as Diablos.XPWithHealth["beautifuldata"].
I know, this could look a bit limited. I hope contributions would raise the limit we are in!


### Default Elements

The Elements structure could contain specific values you enter, or constant you are also able to use. Those are listed below.
Instead of writing
```lua
Elements = {"English, "Spanish"}
```
you would need to type a string value which will automatically fill the elements for you.

**[Element list is available here](https://github.com/DiablosCorp/the_perfect_gmodstore_system/wiki/Generic-elements).** I hope we'll add more elements with time.					

## Unfixed and Conditional variables

### Setting variables under another table than the ADDON.GlobalTable

You could have, for example, a Diablos table with all the data inside it **but having a Diablos.Colors table with colors in it**. If you keep it like this, your color variables will be saved in the Diablos table. How to put them in the Diablos.Colors one?
There is a parameter called FixedTable. You can add `FixedTable = Diablos.Colors`, this will not put the variable on the GlobalTable but instead in the FixedTable of a specific variable.


### Setting variables under a certain condition

You maybe want a variable to be set only if it respects a certain condition. For example, the "FineReason" string has to be set only if "IsFining" is set to true. This would look like this, in design:

![condition example 1](https://diablosdev.com/gmod/gmodstore/addon/medias/cond_example_1.gif)
![condition example 2](https://diablosdev.com/gmod/gmodstore/addon/medias/cond_example_2.gif)

This can be done with the Cond parameter, which needs a function returning a boolean. This could look like:

```lua
Cond = function() return ADDON.GlobalTable.IsFining == true end
```

every time a server owner changes a value on the VGUI, Cond will be verified on all the variables so if the function returns false then the variable won't appear in the scroll list.
**Note:** _If you are ordering your variables, you should still order it as if the variable is always here._