#Item 

General Item class. [Charms](Charm) are a more specialized class of Item.

##Static attributes

```java
Map<String, Item> knownItems;
```
Collection of known itemIds, used for instancing and direct Item fetch through Id. 

##Static methods

```java
Item newInstance(String name);
Item fromId(String itemId);
String computeId(String name);
```

`newInstance(String)` checks `knownItems` for an item with a matching `itemId` (after computing it from its `name`). If it exists, it's returned. If not, a new instance is created, added to `knownItems`, then returned.

`fromId(String)` differs from `newInstance(String)` by not attempting to create a new object; instead, if it doesn't exist, null is returned.

`computeId(String)` calculates the `itemId` that an instanced `Item` would have for the supplied `name`.

###Usages
**NOTE:** Assumes `Item` is a static import for simplicity. Depending on your import policy, you may need to add `Item.` before the method to make it work.

Checking if an `Item` exists:
```java
String itemName = "Feather";
boolean itemExists = fromId(computeId(itemName)) != null; //This could also be used to directly fetch the Item if it exists
```

Creating a new Item:
```java
Item feather = newInstance("Feather");
```

##Attributes
```java
String name;
String itemId;
int value;

List<Monster> droppingMonsters;
```
