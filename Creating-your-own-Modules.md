# Making your own Module

Frustrated at the fact that the stock API doesnt have a module that you want? Dont worry! You can just make your own.

First, make the class that you want to make your custom module. Then make it extend ItemModule.

```java
public class RightClickItemModule extends ItemModule
```

Modules are just listeners that are registered for you, you can write out all of your conditions for the module like you would a normal listener. 

```java
    @EventHandler
    public void onPlayerRightClicksWithItem(PlayerInteractEvent event) throws InvocationTargetException, IllegalAccessException {
        if (!event.getAction().toString().toLowerCase().contains("right")){
            return;
        }
        if (isItem(event.getItem())){
            getMethod().invoke(getMainItem().specificInstance, new Data(event.getPlayer(), event));
        }
    }
```

The ItemModule class has a method called `isItem()`, which just checks if the passed in itemstack is the one that is the instanced item using the module. The line `getMethod().invoke(getMainItem().specificInstance, new Data(event.getPlayer(), event));` is where the actual module will trigger for the item. If you prefer, you can pass in whatever you'd like in the `invoke()` method, aslong as the first parameter is `getMainItem().specificInstance` and the method that annotated the module takes in the rest of the arguments.

The Data object that was made is a subclass inside of the RightClickItemModule, it is what allows the annotated method that uses the module to get data from the module itself.

Yours can look like whatever you want (With whatever methods or objects you want to store), but for this example, it looks like this:

```java
    public static class Data {

        final Player player;
        final PlayerInteractEvent event;


        public Data(Player player, PlayerInteractEvent event) {
            this.player = player;
            this.event = event;
        }

        public Player getPlayer() {
            return player;
        }

        public PlayerInteractEvent getEvent() {
            return event;
        }
    }
```

After that, you're done. You can use your custom module like you would a stock module, like so:

```java
    @DeclaredModule(moduleClass = RightClickItemModule.class)
    public void onRightClickTest(RightClickItemModule.Data data){
        data.getPlayer().sendMessage("You smell!")
    }
```