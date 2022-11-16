Key: `customcrafting:nbt/merge`

Merges the same NBT Tags from all selected items into the result.

The NBTQuery constructs a NBTCompound with the data requested by the query.
That NBTCompound is then merged with the NBT of the result.

```json5
{
  "key" : "customcrafting:nbt/merge",
  "query": {
    // NBTQuery
  }
}
```