Charms are specialized [Items](Item). They differ from their superclass in the following ways:
* `droppingMonsters` is set to null, and cannot be initialized, nor can (as is) [Monsters](Monster) be added to the list (otherwise it would be massive).
* There is only a set number of possible Charms (known beforehand) and `knownItems` is always initialized with these (if need be).

##Enumerations
```java
enum KnownCharms{
    GOLD_CHARM, GREEN_CHARM, CRIMSON_CHARM, BLUE_CHARM, ELDER_CHARM, ABYSSAL_CHARM, OBSIDIAN_CHARM, TALON_BEAST_CHARM; 
}
```