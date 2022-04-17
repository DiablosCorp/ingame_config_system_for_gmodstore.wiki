### Ordering variables

#### Adding categories

You have configured your addon, however your variables are:
- unordered
- under the same page with a huge scroll panel
- in a "Default" category

This is possible to create categories!
To do so, just add the Category parameter to every variable. The Category value should have the category name you want to put.


`["Language"] = {Category = "General", Tip = "Choose the language of the addon", Default = "English", Elements = {"English", "French", "Spanish"}}, `

This line would put the Language variable on a category called "General". If you have 50 variables with 5 different Category parameter values, then it will generate 5 categories. Server owners will be able to click on them to filter some data.

Categories will be generated... but it doesn't mean they are how you want them to be, since they will have an auto-generate order and variables will also be unordered under categories.

#### Sorting categories

To sort categories, you need to create a Categories table under the ADDON table.
On this table, you need to put the category names as keys and ordered numbers as values. If you want a "Colors" category to appear next to the "General" category but before the "Download" one, then you can do so:

```lua
ADDON.Categories = {
	["General"] = 1,
	["Colors"] = 2,
	["Download"] = 3,
}
```

There will be the General category first, then Colors category then the Download one. The important here is to put the category name and sequential numbers.


#### Sorting variables under categories

Let's assume you have ordered and proper categories to categorize your variables... But they're not in a proper order.
It would not make sense to order them alphabetically or anything, so you need to.... add a parameter!
Add the **Order** parameter with sequential numbers to sort them. This will look like:

```lua
["Language"] = {Category = "General", Order = 1, Tip = "Choose the language of the addon", Default = "English", Elements = {"English", "French", "Spanish"}},
["AdminGroups"] = {Category = "General", Order = 3, Tip = "Choose the admin groups which can edit things", Elements = gmodstore.UserGroups, SingleRange = false},
["Optimization"] = {Category = "General", Order = 2, Tip = "Value for optimization. The lower the value will be, near a training entity the player will have to be to see the draw information above ents.", Default = 800},
```
	
Here, you have three variables in the same category. The first variable will be Language, then Optimization (with Order = 2), then AdminGroups (with Order = 3).
If you have variables in other categories, then you need to recreate an order: each category **having its own order starting from 1**.


The variables will now be sorted!