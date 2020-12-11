To easily bind certain actions or listeners to a tool, similar to WorldEdit's [Tools](https://worldedit.enginehub.org/en/latest/usage/tools/tools/), Selene offers a simple way to create tools through the `Tool Binding` extension. The extension is part of Selene's integrated extension set.

It provides an easy way to bind executable actions to `Item<?>`s through a publicly available dynamic `Key`. Tools can be bound to anything that isn't a block, and isn't `Item.AIR` (aka 'None').

## Building a tool
Tools can be built using `ItemTool.builder()`, allowing the ability to add filters to when the tool should execute, as well as modify the `Item` once the tool is bound. By default the ItemTool builder provides the ability to filter for a specific player, for when player is sneaking or standing, for a specific click type (primary or secondary click), for the hand which the tool is in (main- or off-hand), and the ability to add custom filters based on the `ToolInteractionEvent` which includes all the required context of a interaction.

For example, we can build a tool which sends our player the message `Hello ${player}!` when they use the tool in their off-hand, while sneaking, with a secondary click, but only while they are in the world 'Plots'.
```java
Player player = /* ... */
ItemTool tool = ItemTool.builder()
        .only(player)
        .only(Hand.OFF_HAND)
        .only(Sneaking.SNEAKING)
        .only(ClickType.SECONDARY)
        .only(event -> "Plots".equals(event.getPlayer().getWorld().getName()))
        .perform((p, i) -> p.send("Hello " + p.getName() + '!'))
        .build();
```

## Providing and clearing
To give our new tool to the player, we can then use the following:
```java
Item<?> item = /* ... */
item.set(ToolBindingExtension.TOOL, tool);
player.giveItem(item);
```
If we wish to let our player unbind the tool they are holding, we can remove the key from the item in their hand, and give them back the now cleared item:
```java
Item<?> item = player.getItemInHand(Hand.MAIN_HAND);
item.remove(ToolBindingExtension.TOOL);
player.setItemInHand(Hand.MAIN_HAND, item);
player.send("Cleared!");
```