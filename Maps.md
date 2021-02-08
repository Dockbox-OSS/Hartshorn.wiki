Each map has a unique entry id, also known as the `mapId`. As they can be created manually, an owner is to be assigned to it. Owners are stored in a SQLite database, mapping the `mapId` to the `Identifiable`'s `UUID`.

Custom maps can be created in several different ways:
- Single (`1*1`) maps
```java
BufferedImage image = ...;
Player owner = ...;
CustomMap map = CustomMap.of(image, owner);
```
- Multi (`n*n`) maps, returned in a `Map` containing the 2D index of the map, and the map itself
```java
BufferedImage image = ...;
Player owner = ...;
Map<Integer[], CustomMap> maps = CustomMap.of(image, 2, 3, owner);
```
Alternatively, multi maps can also be created as follows:
```java
BufferedImage image = ...;
MultiSizedImage multiImage = new MultiSizedImage(image, 2, 3);
Map<Integer[], CustomMap> maps = CustomMap.of(multiImage, owner);
```  

Additionally, it is possible to get an existing `CustomMap` using its `mapId`, or from an existing `Item` instance
```java
int mapId = 1;
CustomMap map = Selene.provide(CustomMapService.class).getById(mapId);
```
```java
Item item = player.getItemInHand(Hand.MAIN_HAND).get();
CustomMap map = Selene.provide(CustomMapService.class).derive(item).get();
```

Finally, you can also get all maps owned by a given `Identifiable`
```java
Identifiable owner = ...;
Collection<CustomMap> maps = Selene.provide(CustomMapService.class).getFrom(owner);
```

To allow developers to easily prepare images to be uploaded to maps, a new `ImageUtil` class was added. This class allows for various types of manipulation on images:
- `ImageUtil#split(BufferedImage, int width, int height)`: creates a new `MultiSizedImage` from the given image
- `ImageUtil#scaleToFit(BufferedImage, int widht, int height)`: scales a image to fit inside the given dimensions (without cropping, without stretching)
- `ImageUtil#scale(BufferedImage, BufferedImage background, ScaleMode)`: scales a image to fit inside the given background using a given `ScaleMode`
- `ImageUtil#applyDitherPalette(BufferedImage, DitherMode, double colorBleedReduction)`: applies a given dither palette to the image