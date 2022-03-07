There were a couple of changes in the v1.6.5.0 version that might interfere with the usually easy updating.

If you encounter any problems, have a look at the sections below.
It should hopefully help you updating, if you still encounter errors or issues please join the discord.

## The folder in which the recipes/items are saved was renamed.
This should happen automatically, but it seems to not work for some.<br/>
If you find that your `recipes` folder wasn't renamed to `data`, and/or the `data` folder only contains the default configs do the following:<br/>
1. Stop the server<br/>
2. delete the created `data` folder<br/>
3. rename the `recipes` folder to `data`<br/>
4. start the server

## The "knowledge book" and "advanced workbench" have new items and recipes!
You might find that the old knowledge book items no longer work and there are two of them.<br/>

You can delete the old ones and then use the new `customcrafting:recipe_book` and `customcrafting:advanced_crafting_table`.<br/>
The plugin did not delete the configs of the old items, because you might have edited them and wouldn't have liked the update to just delete them.<br/>
**The item and recipe for the `customcrafting:recipe_book` is disabled by default and you need to enable it in the config under `recipe_book.reset`.**

## Some Config values reset
Due to the overall name changes, some config values changed too.<br/>
All you can do is update the config to the new values.<br/>
For the changes have a look at the config docs here: [Config Docs](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/Config)

Remember to stop the server before editing it!