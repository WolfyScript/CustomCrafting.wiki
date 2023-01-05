Result Targets target specified ingredient slots in the recipe and merge specific NBT into the result.  

This makes it possible to handle variable NBT tags in recipes that should have an impact on the result, without creating hundreds (or thousands) of variations of a recipe, or coding your own complex recipe.  
That can be enchantments that should be applied from a book to the result, item repair, or an item name that should be transferred to the result.   

If the included merge adapters are not enough, you can also code and register your own.

```json5
"result" : {
    "target" : {
        "mergeOptions" : [ 
            {
                "slots" : [ 0 ], //The slots to target
                "adapters" : [ 
                    {
                        "key" : "customcrafting:enchant"
                    }, 
                    {
                        "key" : "customcrafting:enchanted_book"
                    }
                    //...optional more adapters 
                ]
            }
            //...optional other merge options 
        ]
    }
    //...other result options
}
```
In the recipe config, you need to add the `target` field to your result.  
Inside that target, you need to add the `mergeOptions` array field.  

Now you are able to set as many MergeOptions as you want.   
Each merge option consists of:  
`slots` – The slots to target in the recipe.  
`adapters` – The adapters to use for the selected slots.  

# Included Adapters
* [Damage](./Merge-Adapter-|-Damage)
* [Display Name](./Merge-Adapter-|-Display-Name)
* [Display Lore](./Merge-Adapter-|-Display-Lore) (v4.16.4+)
* [Enchantments](./Merge-Adapter-|-Enchantments)
* [Echanted Book](./Merge-Adapter-|-Enchanted-Book)
* [Book Meta](./Merge-Adapter-%7C-Book-Meta) (v4.16.5+)
* [Banner Patterns](./Merge-Adapter-|-Banner) (v4.16.5+)
* [Firework Rocket](./Merge-Adapter-|-Firework-Rocket)
* [PlaceholderAPI](./Merge-Adapter-|-PlaceholderAPI)
* [NBT](./Merge-Adapter-|-NBT)

<br/>

# Custom Adapter
TODO