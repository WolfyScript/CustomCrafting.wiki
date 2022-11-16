Key: `customcrafting:nbt/merge`

Merges the same NBT Tags from all selected items into the result.

The [NBTQuery](https://github.com/WolfyScript/WolfyUtilities/wiki/NBT-Tools-%7C-NBTQuery) constructs a NBTCompound with the data requested by the query.
That NBTCompound is then merged with the NBT of the result.

**Properties:**  
`query`: The [NBTQuery](https://github.com/WolfyScript/WolfyUtilities/wiki/NBT-Tools-%7C-NBTQuery) to find the NBT Tags to merge.

```json5
{
  "key" : "customcrafting:nbt/merge",
  "query": {
    // NBTQuery
  }
}
```