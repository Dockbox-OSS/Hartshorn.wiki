Sometimes it can be useful to access data in a relational model. For example when transforming database values to Java objects. Often this data will have a relational structure, which can be tedious to perform using DTO's if the dataset isn't large enough to warrant such transactions. The `Table` data structure provides an easy and efficient way to store database tables which can be joined, filtered, sorted, and more.

## Column Identifiers
A `Table` stores data in a similar fashion to regular SQL tables. Each `Table` has a set of columns which are identified by `ColumnIdentifier<T>`s. The `ColumnIdentifier<T>` indicates the identifier, but also the data type of a given column. As `ColumnIdentifier<T>` holds a generic type, it cannot currently be implemented by enums. To resolve this Selene offers a `SimpleColumnIdentifier<T>` type, which can be defined as follows:
```java
public class Identifiers {
    public static final ColumnIdentifier<Object> IDENTIFIER = new SimpleColumnIdentifier<>("identifier", Object.class);
}
```
You can use anything that implements `ColumnIdentifier` as a identifier.

## Table Usage
An example of where you may use a Table is when loading moderation data of players, looking for a specific player's earlier moderation. First we'll need to create the tables which will be present. This will be a table with the name and UUID of all known players, and a table with the UUID of a player and the moderation actions performed on the player. To create the table, we'll first need to have identifiers for the columns.
```java
public class Identifiers {
    public static final ColumnIdentifier<String> NAME = new SimpleColumnIdentifier<>("name", String.class);
    public static final ColumnIdentifier<String> REASON = new SimpleColumnIdentifier<>("reason", String.class);
    public static final ColumnIdentifier<UUID> UNIQUE_ID = new SimpleColumnIdentifier<>("uniqueId", UUID.class);
    public static final ColumnIdentifier<ModerationType> MODERATION_TYPE = new SimpleColumnIdentifier<>("modType", ModerationType.class);
}
```
From there, we need to create a Table. We'll use the newly created column identifiers for this.
```java
Table players = new Table(Identifiers.NAME, Identifiers.UNIQUE_ID);
Table actions = new Table(Identifiers.UNIQUE_ID, Identifiers.MODERATION_TYPE, Identifiers.REASON);
```

TODO
- Adding using:
  - pre-made TableRow
  - Ordered parameters
  - Custom type fields and annotations
- Join
- Where
- Select