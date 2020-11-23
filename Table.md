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
Before using our tables, we'll first need to populate them with data. You can add data to a Table using `#addRow`. This method has three ways of inserting data:
- Using a pre-made `TableRow`
- Using ordered parameters
- Using custom objects

### Adding Data: TableRow
A `TableRow` represents a row inside a table, but is not bound to a specific `Table` instance. However, a `TableRow` can only be added to a `Table` if it contains the same columnds as the table. To add a value to a row, you use `#addValue`.
```java
TableRow playerOne = new TableRow();
playerOne.addValue(Identifiers.NAME, "PlayerOne");
playerOne.addValue(Identifiers.UNIQUE_ID, UUID.of(...));
```
Once the row contains the correct columns, it can be added to any table with the same columns.
```java
players.addRow(playerOne);
```

### Adding Data: Ordered Parameters
As columns are ordered inside a `Table`, it is also possible to dynamically create a `TableRow` using ordered values. `#addRow` accepts varargs objects and can attempt to construct a `TableRow` using these values. In our 'players' table we first provided the identifier `NAME` and then the identifier `UNIQUE_ID`.
```java
players.addRow("PlayerTwo", UUID.of(...));
```
As long as the parameters are of the correct data types, a row is automatically created and inserted into the table.

### Adding Data: Custom Objects
As rows often represent information which can be represented by a object, it is also possible to provide a custom object. The table then uses the fields inside that type to generate a `TableRow`. Columns are obtained using their identifier, for example `NAME` has a identifier `"name"`.
```java
public class User {
    private String name;
    private UUID uniqueId;
    //...
}
```
In this case our user can be added as follows.
```java
players.addRow(new User("playerThree", UUID.of(...));
```
However, what if we can't change the field names of `User` and it stores the `name` as `playerName`. In that case we can annotate the field using `@Identifier`.
```java
public class User {
    @Identifier("name")
    private String playerName;
    private UUID uniqueId;
    //...
}
```
In this case the column will be looked up using the provided identifier, instead of the field name.

### Advanced Actions
- Join
- Where
- Select