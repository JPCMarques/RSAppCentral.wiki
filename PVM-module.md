
***
From this point onward, a ***DataContainer*** represents JSON or String arrays, or any other alternative added later on.

Any library object that can, or should, be serialized will provide DataContainer representations, as well as methods to serialize/deserialize them.

This module includes the following

#**Item functions**

```java
DropTable getDropTable(String monsterName)
```
Returns the drop table from the provided monster (library object). 

```java
Monster getMonsterData(String monsterName)
```

Returns the monster library object for the monster name provided, which includes information on experience gains, drop tables, charm drop tables, and slayer master (if applicable).

```java
float calculateAverageKillValue(DropTable dropTable)
```

Given a drop table, calculates the average kill value. Unspecified rates assume the following drop rates:
* Common: 1/10
* Uncommon: 1/100
* Rare: 1/1000
* Very Rare: 1/10000 

The calculation uses ***expected*** drop rates, which means it uses the drop rates directly, which are valid after a large enough number of kills. For the ***chance*** of obtaining a specific item(s) refer to the functions below:

```java
float calculateBinomialRate(String itemName, String monsterName) 
float[] calculateBinomialRates(String itemName)
```

Calculates the chance of obtaining a specific item from a specific monster, or from all monsters.