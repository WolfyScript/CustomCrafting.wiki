# Custom Recipe Book
By default, it automatically adds all custom recipes to the “Recipes” Category in the Recipe Book.  
The recipe book categories can be edited using the `recipe_book.json` file.  

## Open & View the Book
To open and view the recipe book, you need the permission:
`customcrafting.inv.recipe_book.*`

### CustomItem
CustomCrafting provides a default CustomItem, that opens the plugins' recipe book when interacted with.  
You can get the item via `/cc give customcrafting:customcrafting/recipe_book`, or via the default recipe:
[TODO: Image of recipe here]  

### Command
You can simply open the Book using `/recipes`.  
**Permission:** `customcrafting.cmd.recipes`

<br>

## Lookup single recipes
(Since CC 3.16.1)  
You can view a single recipe using the command `/recipes lookup customcrafting:<folder>/<recipe_key>`  
**Permission:** `customcrafting.cmd.recipes_lookup`

<br>

# Vanilla Recipe Book 
Custom Recipes will not show up in the vanilla recipe book due to limitations.  
2.16+ allows you to enable recipes to be shown inside the vanilla recipe book, but still with the limitations.  
Limitations:
* Ingredients don't support any NBT and won't be displayed in the UI.
* Auto-completion will ignore any NBT of the ingredients.