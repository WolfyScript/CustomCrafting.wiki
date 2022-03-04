These settings are available for all types of recipes.  
Some recipes like Stonecutter & Campfire recipes might not access to conditions and such, but most of the settings can be configured for all recipe types. 

## Result
Every recipe type will probably have some kind of Result output slot.  
In the creator that slot might look simple, you can place in an item, or take one out etc.  
But you can also `Shift + Right-Click` on that slot for most recipes, which will then open another menu called “Result Settings”.  
Go to Result Settings.

## Ingredients
Every recipe type has at least one ingredient slot.  
Similar to the Result slot, you can `Shift + Right-Click` on them to open the advanced “Ingredient Settings”.  
Go to Ingredient Settings.  

## Recipe Group  
Allows you to group your recipes together and prevent a cluttered Recipe Book.  
Recipes with the same group are grouped together into one **single slot**, which will then cycle through the results, to show that the slot contains more than one recipe.

## Hide Recipe
It allows you to hide the recipe in the Recipe Book if you want to.  
By default, it is shown in the Recipe Book.

## Conditions
Conditions further limit the usage of recipes.
* [World](./Condition-|-World)
* [Biome](./Condition-|-Biome)
* [Permission](./Condition-|-Permission)
* [Weather](./Condition-|-Weather)
* [Experience Level](./Condition-|-Experience-Level)
* [Player Scoreboard](./Condition-|-Player-Scoreboard)
* [Advancement](./Condition-|-Advancement)
* [Advanced Crafting Table](./Condition-|-Advanced-Crafting-Table)

> Stonecutter & Campfire recipes don't support conditions!

## Priority
This feature exists for some edge case scenarios where you have two or more recipes that are similar.  
Such an edge case for example would be:  
You have one crafting 9×9 recipe of for example sticks (with no NBT) and the exact meta is disabled.  
Then you add another 9×9 recipe with sticks, but this time they have Custom Model Data.

The problem that might occur is that the first recipe is checked first and therefore overwriting the second one.  
To fix this issue, the first recipe would need to have a lower priority, so it is checked after the second one.  
The best would be to set the priority to `LOWEST` so it is always the one checked last.  

### Priorities
`LOWEST`: Checked last.  
`LOW`   
`NORMAL`: Default priority.  
`HIGH`   
`HIGHEST`: Checked first.  