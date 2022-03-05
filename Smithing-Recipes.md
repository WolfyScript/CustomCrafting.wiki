![Screenshot_20220304_181202](https://user-images.githubusercontent.com/41468455/156810101-2f6f380f-c61e-421a-a303-24d1862cff5b.png)

# JSON
```json5
{
  "@type" : "customcrafting:anvil",
  "group" : "",
  "hidden" : false,
  "vanillaBook" : false,
  "priority" : "NORMAL",
  "checkNBT" : false,
  "conditions" : {
    "values" : [ /* Conditions */ ]
  },
  "blockRepair" : false,
  "blockRename" : false,
  "blockEnchant" : false,
  "repairTask" : {
    /*
     * Type of the repair task:
     * - customcrafting:default
     * - customcrafting:durability
     * - customcrafting:result
     */
    "key" : "customcrafting:durability",
    "durability" : 24
  },
  "repairCost" : 1,
  "applyRepairCost" : true,
  "repairCostMode" : "NONE",
  "base" : { /* Result settings */ },
  "addition" : { /* Ingredient settings */ }
}
```