## Global
`customcrafting.*` (default: `op`)   
Gives permission for everything.  

## Workstations
`customcrafting.workstation.*` Gives access to all workstation features.  
### Cauldron
`customcrafting.workstation.cauldron.*` Gives access to all cauldron workstation features.  
`customcrafting.workstation.cauldron.interact` (default: `true`) Permission to interact and open the cauldron GUI  

## Update Notification
`customcrafting.update_check` (default: `op`) Displays the new update message on join.

## Recipe Conditions
### Permission Condition
> The permission condition allows you to set a custom permission string.  
> The permission here is the default one.  

`customcrafting.craft.*` (default: `op`)

## Inventory
`customcrafting.inv.*` (default: `op`) Gives access to all the GUI interfaces.

### MainMenu
`customcrafting.inv.none.*` (default: `op`)  
  
`customcrafting.inv.none.patrons_menu` Access to the Patreon menu  
`customcrafting.inv.none.settings` Access to the Settings  
`customcrafting.inv.none.recipe_list` Access to the Recipe List  
`customcrafting.inv.none.item_list` Access to the Item List  

### Recipe Book
`customcrafting.inv.recipe_book.*` (default: `true`) Access to the overview and all the other sub menus of the custom recipe book.  
  
`customcrafting.inv.recipe_book.main_menu` (default: `true`) Access to the MainMenu  
`customcrafting.inv.recipe_book.recipe_book` (default: `true`) Access to the Recipe Overview  

### Recipe View
`customcrafting.inv.recipe_view.*` (default: `true`) Access to the menus to view a single recipe via the lookup command.

`customcrafting.inv.recipe_view.single_recipe` (default: `true`) Access to the recipe view.

### Recipe Creator
`customcrafting.inv.recipe_creator.*` (default: `op`) Access to all the Recipe Creator menus.

`customcrafting.inv.recipe_creator.crafting`  
`customcrafting.inv.recipe_creator.cooking`  
`customcrafting.inv.recipe_creator.anvil`  
`customcrafting.inv.recipe_creator.cauldron`  
`customcrafting.inv.recipe_creator.stonecutter`  
`customcrafting.inv.recipe_creator.grindstone`  
`customcrafting.inv.recipe_creator.elite_crafting`  
`customcrafting.inv.recipe_creator.elite_crafting_settings`  
`customcrafting.inv.recipe_creator.brewing_stand`  
`customcrafting.inv.recipe_creator.smithing`  
`customcrafting.inv.recipe_creator.conditions`  
`customcrafting.inv.recipe_creator.conditions_add`  
`customcrafting.inv.recipe_creator.result`  
`customcrafting.inv.recipe_creator.ingredient`   
`customcrafting.inv.recipe_creator.tag_settings`  
`customcrafting.inv.recipe_creator.tag_list`  
`customcrafting.inv.recipe_creator.item_editor`  

## Item Creator
`customcrafting.inv.item_creator.*` (default: `op`) Access to the full Item Creator  

`customcrafting.inv.item_creator.main_menu` (default: `op`) Access to the Item Creator main menu.

## Elite Crafting Table
`customcrafting.inv.crafting.*` (default: `op`) Access to all menus of the Elite Crafting Table (2x2 - 6x6)  

`customcrafting.inv.crafting.crafting_grid2`  
`customcrafting.inv.crafting.crafting_grid3`  
`customcrafting.inv.crafting.crafting_grid4`  
`customcrafting.inv.crafting.crafting_grid5`  
`customcrafting.inv.crafting.crafting_grid6`

## 

```yml
customcrafting.*:
    default: op
    children:
      customcrafting.inv.*:
        default: op
        children:
          customcrafting.inv.recipe_book_editor.*:
            description: The menus of the Recipe Book Editor
            children:
              customcrafting.inv.recipe_book_editor.editor_main:
                default: op
              customcrafting.inv.recipe_book_editor.categories:
                default: op
              customcrafting.inv.recipe_book_editor.filters:
                default: op
              customcrafting.inv.recipe_book_editor.category:
                default: op
              customcrafting.inv.recipe_book_editor.filter:
                default: op
          customcrafting.inv.potion_creator.*:
            description: The menus of the Potion Creator
            children:
              customcrafting.inv.potion_creator.potion_creator:
                default: op
              customcrafting.inv.potion_creator.potion_effect_type_selection:
                default: op
      customcrafting.cmd.*:
        description: The permission for all the available commands
        default: op
        children:
          customcrafting.cmd.info:
            default: op
          customcrafting.cmd.help:
            default: op
          customcrafting.cmd.studio:
            default: op
          customcrafting.cmd.reload:
            default: op
          customcrafting.cmd.give:
            default: op
          customcrafting.cmd.database:
            default: op
          customcrafting.cmd.lockdown:
            default: op
          customcrafting.cmd.debug:
            default: op
          customcrafting.cmd.darkmode:
            default: op
          customcrafting.cmd.recipes:
            description: Permission to open the custom recipe book. Needs customcrafting.inv.recipe_book.* to allow players to open the GUI!
            default: true

```