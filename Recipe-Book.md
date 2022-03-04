# Custom Recipe Book
By default, it automatically adds all custom recipes to the “Recipes” Category in the Recipe Book.  
The recipe book categories can be edited using the `recipe_book.json` file.  

### Main menu
<img src="https://user-images.githubusercontent.com/41468455/156798484-04fa8bc3-0f50-4a61-88be-d4607120357e.png" width=450 alt="Recipe Book Main menu"/>

### Category menu
<img src="https://user-images.githubusercontent.com/41468455/156799301-ad984194-026a-48ec-9845-a39ac135abab.png" width=450 alt="Recipe Book Category menu"/>


## Open & View the Book
To open and view the recipe book, you need the permission:
`customcrafting.inv.recipe_book.*`

### CustomItem
CustomCrafting provides a default CustomItem, that opens the plugins' recipe book when interacted with.  
You can get the item via `/cc give customcrafting:customcrafting/recipe_book`,  
or via the default recipe:  
<img src="https://user-images.githubusercontent.com/41468455/156797647-8685e99f-bf16-4677-a34e-2b8df5e719df.png" width=380 alt="Default Recipe Book Recipe"/>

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
* Auto-completion will ignore any NBT of the ingredients
