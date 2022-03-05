To use and create Brewing recipes, you first need to enable it in the `config.yml` under `recipes.brewing`  

![Screenshot_20220304_181556](https://user-images.githubusercontent.com/41468455/156810792-b89c6ec9-e688-4e4e-880d-83d00e06ea5b.png)

# JSON
```json5
{
  "@type" : "customcrafting:brewing_stand",
  "group" : "",
  "hidden" : false,
  "vanillaBook" : false,
  "priority" : "NORMAL",
  "checkNBT" : true,
  "conditions" : {
    "values" : [ /* Conditions */ ]
  },
  "allowedItems" : { /* Ingredient settings */ },
  "ingredients" : { /* Ingredient settings */ },
  "fuelCost" : 1,
  "brewTime" : 80,
  "durationChange" : 0,
  "amplifierChange" : 0,
  "resetEffects" : false,
  "effectColor" : null,
  "effectRemovals" : [ ],
  "result" : { /* Result settings */ },
  "effectAdditions" : [ ],
  "effectUpgrades" : [ ],
  "requiredEffects" : [ ]
}
```