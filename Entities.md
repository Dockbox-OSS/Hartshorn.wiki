## Creating, summoning and killing entities
Entities can be created through two different methods:
- Assisted factory injection
- EntityType registrations

While assisted factory injection is available, it is not recommended to use this approach. Instead, the `EntityType` of an entity should be used. Native entity types are registered in the `EntityTypes` catalog. Each `EntityType` can be created directly at a given location, this does not summon the entity, but does set its base location. The entity can be summoned directly after being created using `Entity#summon`, either at its base location or a provided location.
```java
Player player = ...;
ArmorStand armorStand = EntityTypes.ARMOR_STAND.create(player.getLocation());
armorStand.summon(); // Summons the armor stand at the player's position
```
If an entity needs to be despawned, `Entity#destroy` can be used. This will remove the entity from the world, important to note is that the entity can no be summoned again unless `Entity#copy` is used.
```java
ArmorStand armorStand = ...;
armorStand.summon();
armorStand.destroy();
```

## Copying entities
Entities can be copied, keeping their configured data (including persistent data), using `Entity#copy`. This creates a new unique entity based on the values of the original entity. As the entity is a new instance, it can be summoned again even after its origin was destroyed.
```java
ArmorStand armorStand = EntityTypes.ARMOR_STAND.create(player.getLocation());
armorStand.summon();
armorStand.destroy();

ArmorStand copy = armorStand.copy();
copy.summon();
```

## Custom data
Entities support both dynamic `Key<K, A>`s and `PersistentDataKey<T>`s. See #142 for details on the implementation and usage of these key types.

## A note on NMS provisioning
All entities are currently implemented as delegates of NMS entity types. This allows us to support `PacketEvent`s supporting native entity types, and allows for easy expansion for future entity types. However, when implementing these types the entity implementation should always remain platform specific. While it may be tempting to create a common NMS entity implementation in `selene-nms` modules, this can and will cause issues later on.