#Item 

General Item class. [Charms](Charm) are a more specialized class of Item.

##Static attributes
```java
Map<String, Item> knownItems;
```
Collection of known `Item`s, used for instancing and direct `Item` fetch through `itemId`. 

###[Attribute access](Attribute access)

+ `knownItems> getter`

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

Checking if an `Item` exists:
```java
String itemName = "Feather";
//This could also be used to directly fetch the Item if it exists
boolean itemExists = fromId(computeId(itemName)) != null; 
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
###[Attribute access](Attribute access)
+ `name> getter`
+ `itemId> getter`
+ `value> getter and setter`<sup>1</sup>
+ `droppingMonsters> getter; can be null`

<sup>1</sup>: its setter is in the form of the `updateValue()`, which updates the item value with latest data from the wiki.