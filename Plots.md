Hartshorn offers the ability to interact with optional plot plugins on a server through a safe and abstracted API. The API offers a variety of plot-related events, plot flags and persistence, and more. A single plot, whether it is claimed or not, is represented by a `Plot` instance offering access to a potential plot owner, the flags and properties of that plot, getting locations various plot aspects, etc.

## Flags
A plot can have a variety of flags set, representing anything from the plot name to the weather inside the plot region. Each flag has an id, description, and a type. The id is what can typically be used by a player to set the flag. The description is typically provided to the player when they request more information for the specific flag.  
Due to their use, the id is non-translatable, and the description is. Because of this the id is represented by a simple `String`, and the description by a `ResourceEntry`.  

As flags are persistent, they need to be (de)serialized to a single value. To support this any flag will need to implement both `serialize` and `parse` logic. As seen in the following example:
```java
public class WeatherFlag extends AbstractPlotFlag<Weather> {
    
    public WeatherFlag(String id, ResourceEntry description) {
        super(id, description);
    }

    @Override
    public String serialize(Weather object) {
        return String.valueOf(object.getGameStateId());
    }

    @Override
    public Weather parse(String raw) {
        int gameState = Integer.parseInt(raw);
        return Weather.getByGameStateId(gameState);
    }

    @Override
    public Class<Weather> getType() {
        return Weather.class;
    }
}
```
A flag for a specific type only needs to be defined once, and several flags for this type can then be added simply by defining a field for them. Once a field is created however, the flag needs to be registered so it can be used by the underlying plot plugin(s).
```java
public static final PlotFlag<Weather> WEATHER = new WeatherFlag("weather", Resources.WEATHER_DESCRIPTION);

@Listener
public void onServerStarted(ServerStartedEvent event) {
    WEATHER.register();
}
```

## Properties
Besides flags, plots also carry a set of properties (or components). These properties represent constant properties of the plot itself, like the blocks used to construct the plot floor, walls, etc. As these properties are dynamic, they are not available through typical getters and setters, and are instead provided through `Key`s. Keys can be accessed in different ways, either through `PlotKeys` which provides constants for each `Key`, or through `PlotProperties` which provides switchable enum constants carrying the `Key`. It is also possible to add custom keys to plots.
```java
Plot plot = Plot.getById(world, x, y);
// Direct constant
plot.set(PlotKeys.FLOOR, Item.of("red_wool");
// Enum constant
int size = plot.get(PlotProperties.SIZE.getKey());
```

## Memberships
Each plot can have a set of members, each member carrying a specific membership representing different permissions. The default memberships are:
- `Owner`: typically a single player, the player who claimed the plot
- `Trusted`: zero or more players, who are able to build on the plot but unable to change flags/properties
- `Member`: zero or more players, who are able to build on the plot while the `Owner` is online, they are also unable to change flags/properties
- `Denied`: zero or more players, who are unable to enter the plot
- Default behavior is to allow players to enter a plot, while being unable to build or change flags/properties
Plots offer the ability to get all players of a specific membership, and check if a given player has a specific membership.
```java
Plot plot = ...;
Collection<Player> trustedPlayers = plot.getPlayers(PlotMembership.TRUSTED);
```
```java
Player player = ...;
boolean isDenied = plot.hasMembership(player, PlotMembership.DENIED);
```

## Events
The Plots module also provides a variety of plot events, offering the ability to act before certain actions are performed.
### Flag events
- `PlotFlagAddedEvent`: Fired before a flag is added to a plot (_Cancellable_)
- `PlotFlagRemovedEvent`: Fired before a flag is removed from a plot (_Cancellable_)

### Membership events
- `ClaimPlotEvent`: Fired before a plot is claimed, setting the membership of the player to `Owner` (_Cancellable_)
- `PlotMembershipChangedEvent`: Fired before the membership of a player is changed.

### Merge events
- `PlotMergeEvent`: Fired before a plot is manually merged by the plot owner (_Cancellable_)
- `PlotAutoMergeEvent`: Fired before a plot is automatically merged, typically by a plugin (_Cancellable_)
- `PlotUnlinkEvent`: Fired before a plot is unlinked (unmerged) by the plot owner (_Cancellable_)

### Other events
- `ClearPlotEvent`: Fired before a plot is cleared, providing the world and coordinates of the plot instead of the `Plot` instance (_Cancellable_)
- `DeletePlotEvent`: Fired before a plot is deleted, providing the world and coordinates of the plot instead of the `Plot` instance (_Cancellable_)
- `PlotChangePropertyEvent`: Fired before a plot property is changed (floor, border, etc)