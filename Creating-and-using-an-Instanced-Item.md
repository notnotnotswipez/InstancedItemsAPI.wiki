# Using and creating an instanced item.

## Creation of the instanced item.

Make a class that extends InstancedItem, like so

```java
    public class TestItem extends InstancedItem
```

When you create the constructor, make sure to define the identifier and the itemstack yourself in the super(). Make sure that your current class' constructor takes no arguments.

```java
    public TestItem() {
        super("testitem", new ItemStack(Material.DIRT));
    }
```

After that, you can start adding modules to your item, modules in this API are functionality pieces that add in preset features to your item which you can specify on their definition.

For example, making an item that you want to make do something on right click is as simple as:

```java
    @DeclaredModule(moduleClass = RightClickItemModule.class)
    public void onPlayerTestRightClicks(RightClickItemModule.Data data){
        data.getPlayer().sendMessage(ChatColor.RED+"This worked.");
    }
```

For getting information from modules, the annotated method needs to have a parameter which takes in the selected modules subclass called Data, this is the common format for the *stock modules in the api*, if you want to have your own system for modules that you make yourself, that's fine. But it will be good practice to follow this format when making your own modules.

Since this class will have its own instance for each item, we can do instance related object things easily, like counting the amount of times that somebody right clicked with this item.

```java
    int timesRun = 0;

    @DeclaredModule(moduleClass = RightClickItemModule.class)
    public void onPlayerTestRightClicks(RightClickItemModule.Data data){
        data.getPlayer().sendMessage(ChatColor.RED+"This worked.");
        timesRun++;
        Bukkit.broadcastMessage(ChatColor.RED+""+timesRun+"");
    }
```



This will count the amount of times run and broadcast the amount stored in the instance, removing the need for persistent data containers to count the amount of times run yourself on a per item basis.

## Registration of the instanced item.

Instanced items need to be registered, registration for these items is preformed like so:

```java
    InstancedItemsRegistry.register(TestItem.class, "testitem");
```

When registering your instanced item, the first argument for the register method takes in the class of the item that you are attempting to register, the second argument should be the same as the identifier that you set inside of your instanced items constructor (If it isnt, things will break).


## Getting a copy of the instanced item.

Instanced items can be gotten in the registry using the method `getCachedInstance()`. Which can be used like so:

```java
    InstancedItemsRegistry.getCachedInstance("testitem").copy(TestItem.class);
```

Reminder, that although the `getCachedInstance()` method returns a InstancedItem object, do not use this directly from the cache, you need to run the copy method to get a functional version of the InstancedItem object.

The argument for the `getCachedInstance()` method takes in the identifier that you set in the registry for it, and in the constructor for your item. The argument for the `copy()` method takes in the class of your instanced item, do not be confused however, it returns a generic InstancedItem object.

To get the Itemstack of your instanced item, you must call the `getBaseItem()` method on it, after that, you can enjoy your instanced item to your hearts content :)

