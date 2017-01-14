##Attributes
```java
String name;
String itemId;
int value; 

List<Monster> droppingMonsters;
```
###Attribute access
+ `name`: getter
+ `itemId`: getter
+ `value`: getter and setter<sup>1</sup>
+ `droppingMonsters`: `addMonster(Monster)`; nullable

<sup>1</sup>: its setter is in the form of `updateValue()`, which updates the item value with latest data from the wiki.