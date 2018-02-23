# Assets

The library uses the native Spine sprite atlases ([SKTextureAtlas](https://developer.apple.com/documentation/spritekit/sktextureatlas)) presented in SpriteKit, but also the opportunities for adding and editing atlases in Xcode IDE.

>Note that the texture atlases of the Spine application itself are not used by the library. So you don't even have to worry about exporting them from there.

>Also you can't use separate images located anywhere in the assets of your Xcode project. All images must be collected in sprite atlases. This is due to the optimizations that SpriteKit applies to sprite atlases.

