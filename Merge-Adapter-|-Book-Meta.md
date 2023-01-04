**Key:** `customcrafting:book`  
**Version:** v4.16.5+ 

### Properties  
#### Page options
* `copyPages` - Required option to copy pages from the target to the result.   
  > default: `false`  
* `replacePages` - Replaces the pages of the result item when enabled; otherwise appends it to the pages of the result.  
  > default: `false`  
* `insertAtPage`  - Specifies where to insert the target pages into the result pages.
  > default: `after last page`  
* `pages` - Specifies the page data that should be included. Either by index or value.  
  > (default: `[]`)  
   * `value` - Checks if the value is in the targets' page and adds it.  
     > (default: `null`)
   * `index` - Adds the page at the specified index and adds it.  
     > (default: `null`)  
   * `condition` - A custom boolean operation to check if the value should be included.  
     > (default: `true`)
* `extraPages` - Additional Pages that are always added to the result.   
  > (default: `[]`)  
* `addExtraPagesFirst` - When enabled, adds the extra lines before copying the pages; otherwise afterwards.  
  > (default: `false`)

### Examples

#### Take a specific lore from an item and add it to the result:
```json5
{
  key: "customcrafting:display_lore",
  lines: [
    {
      value: {
        key: "string/const",
        value: "<grey>Special Enchant IV</grey>"
      }
    }
  ]
}
```

#### Get the first line from the target and add it to the result:
```json5
{
  key: "customcrafting:display_lore",
  lines: [
    {
      index: 0 // Note: if the index is bigger/smaller than the lore size it wraps around.
               // Tip: negative indexes start from the end of the lore.
    }
  ]
}
```

#### Add all target lines to the result:
```json5
{
  key: "customcrafting:display_lore",
  lines: [
    { } // Condition is true by default, and matches each line
  ]
}
```

#### Take the first and last target line and add it to the beginning
```json5
{
  key: "customcrafting:display_lore",
  insertAtIndex: 0,
  lines: [
    {
      index: 0
    },
    {
      index: -1
    }
  ]
}
```