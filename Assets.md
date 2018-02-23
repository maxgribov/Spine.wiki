# Assets

The library uses the native Spine sprite atlases ([SKTextureAtlas](https://developer.apple.com/documentation/spritekit/sktextureatlas)) presented in SpriteKit, but also the opportunities for adding and editing atlases in Xcode IDE.

>Note that the texture atlases of the Spine application itself are not used by the library. So you don't even have to worry about exporting them from there.

>Also you can't use separate images located anywhere in the assets of your Xcode project. All images must be collected in sprite atlases. This is due to the optimizations that SpriteKit applies to sprite atlases.

## Prepare images for animation

Apple devices have screens with different resolutions, so we usually have to prepare multiple versions of the same image:

*images/wiki/assets/spine_wiki_assets_raw_images*

Since Spine doesn't support multiple resolution images, just use basic version image as `orange_bottle.png` from the example above. Use version `@2x` or `@3x` will lead to the fact that the size of the character when you import in Xcode will be incorrect.

## Organizing assets in the Spine project

### No skins

The simplest option when you have no skins for the character. In this case, simply place all images in the `Images` folder of the Spine project. Later, they will be used as the `default` atlas in Xcode:

*images/wiki/assets/spine_wiki_assets_spine_no_skins*

### No default atlas
The second option is to use sub-folders inside the folder Images to group images in subsequent atlases:

*images/wiki/assets/spine_wiki_assets_spine_no_default*

### Skins 
And finally when you have skins, it will be a good idea to spread out the images for a particular skin in the folder with appropriate name. Images that are used independently of skins can be placed simply in the root of the `Images` folder, later in the Xcode project it will be the `default` atlas:

*images/wiki/assets/spine_wiki_assets_spine_skins*

>Technically it doesn't matter how you organize the images in the Spine project. Spine itself there are no restrictions for this. We just organize the images in such a way that they are easier to spread out into Xcode atlases.

