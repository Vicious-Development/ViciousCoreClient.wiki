If you tried to modify the rendering of non-vanilla entities while they were holding an item and had issues, I'm not surprised. You'll need to take one more step for this to be possible unfortunately.
## There are some prerequisites to using this system though.
1. The entity renderer must have a model in its mainModel field. If you or the creator didn't use this, overriding the model won't be possible.
2. Should this field exist, all parts of the model must have ModelRenderer fields (I.E. in ModelBiped, there is a bipedLeftArm field). If these fields do not exist, the OverrideConfiguration system won't work as .json files for each part won't be generated.
3. If all of this exists though, you should be good to get started.

## How to override rendering of modded entities:

1. The easiest way to do this is to first copy the OverrideModelSpider class. At the very least try to understand it. 
2. Rename the class to something like OverrideModel<originalmodelname>. Extend the original model class
3. The only thing you should have to modify is the render method. You'll need to copy the render method from the original Model. If you can't do that... good luck.
4. Replace the setRotationAngles method with overrideRotationAngles
5. Add a resetTransformations(boxlist) call to the end of the method if necessary. (Sometimes models don't have their rotations reset on the next render)

The next step is to call in your clientInit:
1. RenderOverrideManager.registerOverrideModel(originalModel,originalRenderer,overriddenModelFunction), it should look something like this: 
```java
clientinit(){
   registerOverrideModel(ModelSpider.class, RenderSpider.class, (m)->new OverrideModelSpider((ModelSpider) m))
}
```
That's all you need to do to add support for overriding an unsupported model. You should be able to add OverrideConfigurations for that model now!

**IMPORTANT SPECIAL CASES!!!**
There are a few special cases where this may need some help to work.
1. **If the Model class has ModelRenderer arrays**, the lengths of those arrays must be provided to the OverrideConfigurator
   To do this, call ```OverrideConfigurations.putArrayLengths(modelClass, lengths)``` in your client preInit. The lengths should be inorder of how the arrays appear in the class (line 0 goes before line 1).
   If you fail to do this, the OverrideConfigurations for that model will not be generated properly as they will be assumed to be non-array fields. 
   See ModelSilverfish to see an example of a case of this situation.
   Unfortunately, if the model uses lists of ModelRenderers, VCore does not support modifying lists of renders (yet).