Charms are specialized [Items](Item). They differ from their superclass in the following ways:
* `droppingMonsters` is set to null, and cannot be initialized, nor can (as is) [Monsters](Monster) be added to the list (otherwise it would be massive).
* There is only a set number of possible Charms (known beforehand) and `knownItems` is always initialized with these (if need be).

Contains an enumeration for [possible charms](Possible Charm).