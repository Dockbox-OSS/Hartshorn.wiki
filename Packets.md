Selene offers easy ways to listen for-, send, and modify outgoing packets (packets sent to the player). Typically packets are only available in the Minecraft native sources (NMS), and are thus harder to access without access to these types. Selene resolves this by providing a separate module responsible for NMS types like packets.

## Structure
Packet definitions in Minecraft are typically quite minimal, and only store information in a small quantity of bytes. This makes the packets easier to send to clients, but also makes them harder to understand without [Protocol definitions](https://wiki.vg/Pocket_Minecraft_Protocol). Selene therefore wraps around these packets, allowing easier interfaces to work with.  
Packet wrappers can be found in `org.dockbox.selene.core.packets`, typically carrying the same name as the native packet without the `SPacket` prefix, and instead suffixed by `Packet`. For example `SPacketChangeGameState` becomes `ChangeGameStatePacket`.

## Creating & sending packets
Creating packets is done through Selene's providers, as they require access to a separate module. Depending on the type of packet, you can immediately modify the packet where needed:
```java
ChangeGameStatePacket packet = Selene.provide(ChangeGameStatePacket.class);
packet.setWeather(Weather.RAIN);
```
Packets can be sent to any type implementing `PacketReceiver`, currently this is only implemented by `Player`. To send a packet to a player, simply use:
```java
Player player = ...;
player.send(packet);
```
Native packets are reused per `Packet` instance, making it so player-specific packets require new instances.

## Packet event listening
Selene offers the ability to listen for outgoing packets, enabling you to modify them before they are sent to the player or perform a specific action before it is sent. This hooks into Selene's [Event Bus](https://github.com/GuusLieben/Selene/wiki/Events) using the `PacketEvent<T>`. This event holds a generic reference to the packet, e.g. `PacketEvent<ChangeGameStatePacket>`.  

Like typical event listeners, you need to annotate the listener method with `@Listener` and place the `PacketEvent<T>` as a parameter of the method. Unlike typical event listeners, this also requires one additional annotation to be present, `@Packet`. This annotation provides the type of the wrapped packet. If the `@Packet` annotation is missing, a warning will be posted during startup, and the listener will never post.
```java
@Listener
@Packet(ChangeGameStatePacket.class)
public void onChangeGameState(PacketEvent<ChangeGameStatePacket> event) {
    event.getTarget(); // Returns the player that is receiving the packet
    event.getPacket(); // Returns the ChangeGameStatePacket
}