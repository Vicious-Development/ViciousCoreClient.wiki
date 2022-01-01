Whenever an entity holds an item, usually nothing different happens. Recognizing that some of us want entities to hold guns like they're supposed to be held, the client module allows for entity and item rendering to be modified while an item is held.
There are a few steps to this process, lets get into them.
1. **Create your item class**
```java
public class ItemExample extends ItemGun implements IRenderOverride {
    public ItemExample(String name) {
        super(name);
    }

    @Override
    public void registerRenderers() {   
    }

    @Override
    public HeldItemOverrideCFG getConfiguration() {
        return null;
    }
}
```
This is just an example. All that is required is that your item implements IRenderOverride. One important thing to understand here is that this item is implementing client-sided methods even though this item is likely also present on the server side. There is nothing wrong with this but it is important to understand.

2. **Fully implement IRenderOverride#registerRenderers**
```java
@Override
    public void registerRenderers() {
        ModelRegistryHelper.registerItemRenderer(this, new RenderEnergoRifle());
        renderconfig = ClientOverrideConfigurations.createWhenHeldOverride(this);
        renderconfig.addEntityModelOverrider(ModelBiped.class);
        renderconfig.addEntityModelOverrider(ModelPlayer.class);
    }
```
**ModelRegistryHelper** is a CCL provided system, its not needed for this process but I recommend using the CCL renderer.
**renderconfig** is a reference to a **HeldItemOverrideCFG** object. Obviously we created one by using **ClientOverrideConfigurations#createWhenHeldOverride**.
That method essentially registers a Override config for our item which will have a file created in the resources/vicious/itemrenderoverrides/YOURITEMRESOURCELOCATION/YOURITEMRESOURCELOCATION.json
Next we call **HeldItemOverrideCFG#addEntityModelOverrider** for any of the entities we want the override to apply to. In this case, we want the player and anything that is a instance of ModelBiped. (zombies,skeletons,pigmen,etc...) You may want this to work on spiders as well though, to do so you'd call the same method with ModelSpider.class as a parameter.

3. **When your item is registered, registerRenderers MUST be called. Doing something similar to this will work.**
```java
@Mod.EventBusSubscriber(modid = ExampleMod.MODID)
public class ExampleModItems {
    public static List<Item> itemList = new ArrayList<>();
    public static ItemExampleENERGORIFLE = register(new ItemExample("exampleitem"));
    public static <T extends Item> T register(T in){
        itemList.add(in);
        return in;
    }

    @SubscribeEvent
    public static void register(RegistryEvent.Register<Item> ev){
        IForgeRegistry<Item> reg = ev.getRegistry();
        for(Item i : itemList){
            reg.register(i);
            //Use VC rendering
            if(i instanceof IRenderOverride){
                ((IRenderOverride)i).registerRenderers();
            }
            //Use vanilla rendering
            else ModelLoader.setCustomModelResourceLocation(i, 0, new ModelResourceLocation(i.getRegistryName(),null));
        }
    }
}
```
4. **Start the game, when the items are registered you should see a few new things in the resources/vicious/itemrenderoverrides/YOURITEMRESOURCELOCATION**
You'll see directories for each of the model classes you registered. Within these are .json files for every model renderer of that entity, simply change whatever values you need to. (For reference, the letter each value starts with indicates what it is used for. IE tx means translation x). Rotation values are in degrees because what kind of person uses radians amirite?
5. **you'll probably notice that the way your item renders hasn't changed. How unfortunate. You can fix this in a few ways.**
**Option A: Use the Vicious renderer**
Have your renderer extend RenderModeledItem:
```java
public class RenderExampleItem extends RenderModeledItem {
    public static CCModel defaultmodel = MyLoader.loadModel("x/y/z/location.obj").backfacedCopy();// Counter intuitive, the backfaced copy is what you want.
    //A necessity.
    @Override
    public CCModel getModel() {
        return defaultmodel;
    }
    //A necessity
    public ResourceLocation getModelTexture(){
        return MyResourceCache.EXAMPLEITEMLOCATION;
    }
}
//In that registerRenderers method from step 2 call:
ModelRegistryHelper.registerItemRenderer(this, new RenderExampleItem());
```
GoodEnding: Profit. RenderModeledItem will automatically render the item with the override you've provided.

BadEnding: Time to waste another 10 hours of my life. Either you don't have the override generated OR something else broke OR your item doesn't have a model... Which in this case I don't know why you'd be following this tutorial.
   
**Option B: Access your item's render overrides and do it yourself! Yay!**
```java
HeldItemOverrideCFG cfg = ClientOverrideConfigurations.getWhenHeldOverride(item.getItem());
ItemTransformOverrideCFG r = cfg.getItemConfig();
float scaleX = r.sx.value()
//Use that value how you please
```
GoodEnding: You know how to access variables and get an epic victory royale!

BadEnding: You don't know how to access variables and are very sad and alone in this endeavor :(

**FINAL STEP:** Call /ircfg reload to reload the override configs when you change a value.


**LOOKING TO USE THIS WITH MODDED ENTITIES?** GO [HERE](https://github.com/Vicious-MCModding/ViciousCoreClient/wiki/Rendering-Modification-on-Custom-Entities)