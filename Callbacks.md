# Callbacks

You could also need a callback system: let's suppose you have a language system with a custom function which is verifying the Diablos.Language value to include another language lua file. You would need as a developer to say "hey variables have been updated". This can be done through a hook called "**gmodstore:UpdateAddon**", which is run every time an addon is updated. This hook takes following arguments:

- ID: the ID of the addon updated
- Variables: a list of all the variables (not only those who have been changed). Syntax looks like:
```lua
AdminGroups:
		Value:
				admin	=	true
				superadmin	=	true
AttackSpeedLevels:
		Value:
				1:
						attackspeed	=	0
						xp	=	0
				2:
						attackspeed	=	10
						xp	=	10
				3:
						attackspeed	=	20
						xp	=	25
				4:
						attackspeed	=	25
						xp	=	40
				5:
						attackspeed	=	30
						xp	=	75
				6:
						attackspeed	=	35
						xp	=	100
				7:
						attackspeed	=	40
						xp	=	150
				8:
						attackspeed	=	45
						xp	=	200
				9:
						attackspeed	=	50
						xp	=	300
Blurs:
		Value	=	true
BoneModelBlocklist:
		Value:
				models/error.mdl	=	true
ChangeBones:
		Value	=	true
CoachJob:
		Value:
				1	=	Civil Protection Chief
				2	=	Civil Protection
```

Let's say you want to launch a specific function when a variable has changed on your script.
You need to create a hook, then verify that the ID is about your script, then doing what you want to do.

```lua
hook.Add("gmodstore:UpdateAddon", "Diablos:UpdateLanguage", function(ID, variables) 
    if ID == "5921" then
        Diablos:UpdateCurrentLanguage()
    end
end)
```


Then, if my addon has been updated, I will call my UpdateCurrentLanguage() function which will verify if the language is still the same and if it isn't the case, do what the function wants. When an addon is updated, the content is **updated serverside then broadcasted to the clients so this hook is made shared** for you to put it the side you want.

**Note:** the hook will be called at server startup and when a client joins, as the variables are being updated according to the values saved for the addon.