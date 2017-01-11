Welcome to the RSAppCentral wiki!

This is a centralized repository for support libraries (which can then be further built on) for the development of RuneScape related apps.

It will include the following modules:
* **[PVM](PVM module)** (Player versus Monster)
* **[Skilling](Skilling module)** 
* **[Grand Exchange](GE module)**
* **[Common](Common module)**

The **[PVM](PVM module)** module will provide operations that will build commonly used data structures (JSON strings, String arrays, etc) for data related to **[PVM](PVM module)**: [item and charm](Item) drops, [monster](Monster) data and [droptable](DropTable), [slayer master](SlayerMaster) [assignments](SlayerAssignment), and so on.

**[Skilling](Skilling module)** module will include operations that ease calculation of skill costs and rates, by providing the above mentioned data structures.

**[Grand Exchange](GE module)** will provide price management and outlier control.

Currently, the development is focused on the **[PVM](PVM-module)** module, and will move on to **[Skilling](Skilling module)** afterwards.

**Warning:** Usage examples assume that the exemplified class is statically imported.