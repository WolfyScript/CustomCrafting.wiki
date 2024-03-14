Key: `customcrafting:nbt/merge`

Merges the same NBT Tags from all selected items into the result.

The [NBTQuery](https://github.com/WolfyScript/WolfyUtilities/wiki/NBT-Tools-%7C-NBTQuery) constructs a NBTCompound with the data requested by the query.
That NBTCompound is then merged with the NBT of the result.

**Properties:**  
`query`: The [NBTQuery](https://github.com/WolfyScript/WolfyUtilities/wiki/NBT-Tools-%7C-NBTQuery) to find the NBT Tags to merge.

```hocon
{
  key : "customcrafting:nbt/merge",
  query {
    // NBTQuery
  }
}
```

### Examples:
#### Select all the NBT
```hocon
target {
  mergeOptions: [
    {
      slots: [ 1 ]
      adapters: [
        {
          key: "customcrafting:nbt/merge"
          query {
            includeAll: true
          }
        }
      ]
    }
  ]
}
```

#### Selects Leather armor color, Custom model data, and all attribute modifiers
```hocon
target {
  mergeOptions: [
    {
      slots: [ 1 ]
      adapters: [
        {
          key: "customcrafting:nbt/merge"
          query {
            display { 
              color: true // Selects the Leather Armor Color
            }
            CustomModelData: true // Selects the CustomModelData
            AttributeModifiers: true // Selects all Attribute Modifiers
          }
        }
      ]
    }
  ]
}
```