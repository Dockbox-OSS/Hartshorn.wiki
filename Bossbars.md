Bossbars can be used to provide information to a player consistently, typically regarding the state a player is in. Selene offers an easy way to build and manipulate bossbars, including full user-specific management. Bossbars are built up of several values:
- `Text` (default: empty): The text display above the bossbar
- `Percent` (default: 0): The progress of the bossbar, represented as a percentage (0-100)
- `Style` (default: Progress): The style of the bossbar, indicating whether the bar is one continuous line or separated into 'notches'
- `Color` (default: White): The color of the bossbar  

An example of these styles and colors can be seen here:  
![bossbars](https://i.imgur.com/XmEG01r.png)

## Create bossbars
Selene offers an easy way to build and display bossbars. One common flaw with bossbar construction is that it is possible to create duplicates, causing the player to see two or more copies of the same bossbar. Selene resolves this by adding identifiers to each bossbar, this can be provided by modules to ensure the visible bar is consistent.
```java
Bossbar.builder()
    .withId("SeleneBossbar#1")
    .withPercent(50)
    .withText(Text.of("&3Awesome &bbar!"))
    .withColor(BossbarColor.RED)
    .withStyle(BossbarStyle.NOTCHED_12);
```

## Showing/hiding bossbars
Bossbars can easily be displayed to one or more users, either indefinitely or for a given duration. A duration can be especially useful when providing a notification to the user.  
```java
Bossbar bossbar = ...;
Player player = ...;
bossbar.showTo(player); // Shows indefinitely
bossbar.showTo(player, Duration.ofSeconds(10)); // Shows for 10 seconds

Player player2 = ...;
List<Player> players = Arrays.asList(player, player2);
bossbar.showTo(players); // Shows indefinitely to all players
```
Removing the bossbar happens automatically when a duration is given, however it is also possible to manually remove the bossbar at any time.
```java
Bossbar bossbar = ...;
Player player = ...;
bossbar.hideFrom(player);
```