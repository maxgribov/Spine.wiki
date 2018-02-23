# Assets

The library uses the native SpriteKit texture atlases ([SKTextureAtlas](https://developer.apple.com/documentation/spritekit/sktextureatlas)), and the opportunities for adding and editing sprite atlases in Xcode IDE.

>Texture atlases of the Spine application itself are not used by the library. So you don't even have to worry about exporting them from there.

>Also you can't use separate images located anywhere in the assets of your Xcode project. All images **must** be collected in sprite atlases. This is due to the optimizations that SpriteKit applies to texture atlases.

## Prepare images for animation

Apple devices have screens with different resolutions, so we usually have to prepare multiple versions of the same image:

*images/wiki/assets/spine_wiki_assets_raw_images*

Since Spine doesn't support multiple resolution images, just use basic version image as `orange_bottle.png` from the example above. Use version `@2x` or `@3x` will lead to the fact that the size of the character when you import in Xcode will be incorrect.

## Organising images in the Spine project

### Skins 
When you have skins, it will be a good idea to spread out the images for a particular skin in the folder with appropriate name. Images that are used independently of skins can be placed simply in the root of the `Images` folder, later in the Xcode project it will be the `default` atlas:

*images/wiki/assets/spine_wiki_assets_spine_skins*

### Default atlas

If you have no skins for the character. In this case, simply place all images in the `Images` folder of the Spine project. Later, they will be used as the `default` atlas in Xcode:

*images/wiki/assets/spine_wiki_assets_spine_no_skins*

### Atlases with certain names

Images for atlases with a certain name are added to subfolders inside the `Images` folder:

*images/wiki/assets/spine_wiki_assets_spine_no_default*

>Technically it doesn't matter how you organize the images in the Spine project. Spine itself there are no restrictions for this. We just organize the images in such a way that they are easier to spread out into Xcode atlases, and we could have them properly loaded into SpriteKit.

## Adding images to Xcode project

### Folder

Inside the asset catalog `.xcassets` create a new folder. In this folder further we will create sprite atlases for our character:

*image*

Choose a name for the folder that makes sense in the context of your project and is understandable to you. Later, we will need this name in the project code.

### Sprite Atlases

Inside the folder, create a new sprite atlas:

*image*

Add images to the atlas an additional versions of images for other resolutions:

*image*

By the way, you can add image versions for each platform if you need:

*image*

In the end, it should look something like this:

*image*

This is how the structure of the `Images` folder in the Spine project should look compared to the structure of atlases in the Xcode project:

*image*

### Namespaces

You **must** enable the `Provides Namespace` option on the folder and all nested atlases in Xcode'a attribute inspector:

![](https://github.com/maxgribov/Spine/blob/develop/images/spine_readme_assets_namespace.png)

>If you forget to enable this option, the library will simply not be able to upload images for your character
