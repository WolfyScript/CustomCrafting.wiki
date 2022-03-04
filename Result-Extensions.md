Extensions can be executed on crafting, smelting, and more recipe types. <br>
They need to be configured inside the config file of the recipe due to their complexity.

They are added to the extension array in the result options.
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

Each Extension has its unique NamespacedKey that identifies which one to use. <br>You can have as many extensions with the same key as you need so that you can use the same extension with different settings.<br>
Common options that every extension has, are outer_radius and inner_radius. <br>They are used to configure the affected area, like in which players are detected or where to spawn mobs for example. The implementation depends mainly on the extensions.
```json
{
  "key": "namespace:key",
  "outer_radius": [0.0, 0.0, 0.0],
  "inner_radius": [0.0, 0.0, 0.0],
  ...
}
```

# Included Extensions

<br>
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