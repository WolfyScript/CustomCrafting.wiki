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

## JSON / HOCON
### Alignment (v4.16.4+)
#### Categories
These options allow you to customize the main menu of the Recipe Book that displays the categories.  
##### Properties
`align` - The predefined way of aligning the categories.  
`maxPerRow` - The maximum amount of categories per inventory row.  
`minRows` - The minimum amount of rows used to display the categories. (Max: 5)  
`customSlots` - Mapping of category IDs to custom slots. (e.g. `{ default: 3, customcrafting: 5 }`)  
<br>

### Categories
Categories are displayed in the main menu of the Recipe Book and are the first thing a player sees.  
They are used to group recipes and folders by topics or other things relevant to the gameplay.  

The `options` list contains all the configured categories.  
The `sort` list allows you to specify the order of the categories.
  
#### Category Properties
`id` - Each category requires a **unique** ID.  
`icon` - The material of the icon.  
`name` - The display name of the category.  
`description` - The lore of the category item.
`groups` - The recipe groups to include.  
`folders` - The folders to include.
`recipes` - The recipes to include.  
`auto` - Automatically includes **all** the available recipes.  
<br>

### Filters
Filters are displayed in each category and allow filtering of recipes and folders by group, folder, recipe, and material.  
So for example a food filter, that only displays food items.  

The `options` list contains all the configured filters.  
The `sort` list allows you to specify the order of the filters.

#### Filter Properties
`id` - Each filter requires a **unique** ID.  
`icon` - The material of the icon.  
`name` - The display name of the filter.  
`description` - The lore of the filter item.
`groups` - The recipe groups to include.  
`folders` - The folders to include.
`recipes` - The recipes to include.  
`materials` - The type of items to include.  
`creativeModeTabs` - The type of items to include based on the creative mode tabs. (**Broken in MC 1.19.3+** *Yet to implement a workaround!*)


# Vanilla Recipe Book 
Custom Recipes will not show up in the vanilla recipe book due to limitations.  
2.16+ allows you to enable recipes to be shown inside the vanilla recipe book, but still with the limitations.  
Limitations:
* Ingredients don't support any NBT and won't be displayed in the UI.
* Auto-completion will ignore any NBT of the ingredients
