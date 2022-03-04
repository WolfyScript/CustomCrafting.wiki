
Usually the result contains a single item at a time, but they can be configured with multiple items, from which it chooses one when crafted.  
To set multiple items, you can `shift + right-click` on the result slot, and it will open the Result Options menu.  

![Result Options](https://raw.githubusercontent.com/WolfyScript/CustomCrafting-Wiki/master/wiki/custom_recipes/result_options/01.png)

## Multiple Result Items
When using multiple items as the result, it selects a random item when the recipe is completed.  
That is based on weight, that you can set inside the JSON, or just put more entries of the same item into the list, to increase it's weight.

## Tags
Additionally, you 
Tags are groups of items for easier management of recipes.  
The Tags Button will open the Tag settings to configure the tags and choose from a list of tags.

<br/><br/>

# JSON
```json5
{
    "items" : [ /* Items to use as the result (See weighted results below) */ ],
    "tags" : [ /* Item tags that are added to the list of items */ ],
    "extensions" : [ /* Run extensions when the recipe is completed */ ],
    "target" : { /* Target specific recipe slots and manipulate the result */ }
}
```

## Items & Weighted Results
By default, each item has a weight of `1`, which results in a total weight sum equal to the amount of items.
You can modify the weight of each item entry. Of course, that changes the sum of the weights too.
```json5
{
    "items" : [
        {
            //Optional weight value (double)
            "weight" : 1.4, 
            /*
             Other item settings.
             Like "item" (Spigot Itemstack), "itemsadder", "oraxen", etc.
            */
            "item" : {} 
        }
    ]
}

```

## Tags
For tags, you need to use the format `minecraft:<tag_name>`.  
See [List of Item Tags](https://minecraft.fandom.com/wiki/Tag#Items)! **You can only use item tags!**  
```json5
{
    "tags" : [ 
        "minecraft:logs", //Any kind of log
        "minecraft:leaves", //Any kind of leaf
        //...more tags
    ]
}
```



## Extensions 
They allow you to further enhance the result with actions that are run when the recipe is completed.  
Due to their complexity, they need to be configured in the config.  
```json5
{
    "extensions" : [
        {
            "key": "<namespace>:<key>", //The type of the extension
            //type specific settings...
        },
        //more extensions
    ]
}
```
[**More info about Result Extentions**](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/Result-Extensions). 

## Target
These settings allow you to manipulate the result depending on the ingredient/s. You can target specific Ingredients and merge their NBT together into the resulting item.
```json5
{
    "target" : {
        "mergeOptions" : [ 
            {
                "slots" : [ 0 ],
                "adapters" : [ 
                    {
                        "key" : "customcrafting:enchant",
                        //Type specific options
                    }, 
                    {
                        "key" : "customcrafting:enchanted_book"
                    },
                    //...more adapters 
                ]
            },
            //...more merge options. e.g. to target other slot combinations 
        ]
    }
}
```
[**More info about Result Targets**](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/Result-Target)