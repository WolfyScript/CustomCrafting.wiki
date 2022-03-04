Extensions run actions when a recipe is completed.  
A player is not required for actions to execute, that means they can be executed by crafting, cooking/smelting, smithing, anvil, brewing, and cauldron recipes.  
The recipes that do not support extensions are Stonecutter and Campfire recipes.

# JSON Structure
```json5
{
    "extensions" : [
        {   
            //The type of the extension
            "key": "<namespace>:<key>", 
            //The range of the action (see type specific implementation)
            "outer_radius": [0.0, 0.0, 0.0],
            "inner_radius": [0.0, 0.0, 0.0],
            //...other type specific settings
        },
        //more extensions
    ],
    //Other result settings
}
```
Each Extension has its unique NamespacedKey (`key`) that specifies the type.  
It is possible to have multiple entries of the same type in the `extensions` array.   

`outer_radius` and `inner_radius` are available for every type of extension.  
They are usually used to specify the area around the location, where the recipe was executed.  
That area can be used to find players, spawn mobs, etc.  
The implementation solely depends on the type of extension.

# Included Extensions
* [Command](./Result-Extension-|-Command)
* [Sound](./Result-Extension-|-Sound)
* [Advancement](./Result-Extension-|-Advancement)
* [MythicMobs](./Result-Extension-|-MythicMobs)

<br>

# Custom Extensions

If you would like to create your own extension you can code one yourself and register it into CustomCrafting.

First you need to extend the ResultExtension abstract class:
```java
import me.wolfyscript.customcrafting.utils.recipe_item.extension.ResultExtension;
```
An example Extension looks like that.<br>
It is serialized/deserialized using Jackson, so you need to use annotations like @JsonIgnore if you don't want specific variables to be serialized.<br>
It requires a default constructor. A copy constructor with a clone() method is recommended too.
```java
public class ExampleResultExtension extends ResultExtension {

    private int testValue;

    public ExampleResultExtension () {
        super(new NamespacedKey("your_namespace", "example")); 
        //NamespacedKey must be unique! It is recommended to use your plugin name as the namespace (lowercase, underscores instead of spaces!).
    }

    public ExampleResultExtension (ExampleResultExtension extension) {
        super(extension);
        this.testValue = extension.testValue;
    }

    @Override
    public void onWorkstation(Block block, @Nullable Player player) {
        //Only called when a workstation block exists
    }

    @Override
    public void onLocation(Location location, @Nullable Player player) {
        //Called when a craft is completed by either a player or Workstation
    }

    @Override
    public void onPlayer(@NotNull Player player, Location location) {
        //Only called when a Player exists that caused the craft
    }

    @Override
    public ExampleResultExtension clone() {
        return new ExampleResultExtension(this);
    }

}
```
To register is you need to use the Registry of CustomCrafting.
```java
import me.wolfyscript.customcrafting.Registry;
```
Then just register a new instance of your Extension in your plugins **onLoad()**!
```java
@Override
public void onLoad() {
    getLogger().info("Registering Result Extension");
    Registry.RESULT_EXTENSIONS.register(new ExampleResultExtension());
}
```
After that you can use it in your recipes like any other Extension.