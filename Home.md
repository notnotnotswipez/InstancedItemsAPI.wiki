Welcome to the InstancedItemsAPI wiki!

When using the API, always make sure to set your plugin in your on enable method, like so:

```java
    @Override
    public void onEnable() {
        InstancedItemsAPI.setPlugin(this);
    }
```