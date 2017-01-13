Manages instances of a class by the usage of generics.

The generic used, `ManagedClass` should be of the class that will contain a static instance of this object and that delegates the responsibility of instance management to `InstanceManager`. The managed class should also possess an [IdComputer](IdComputer) that needs to be passed to the `InstanceManager`'s constructor.

The managed class should also pass an implementation of [FactoryConstructor](FactoryContructor).

##Attributes
```java
Map<String, ManagedClass> knownInstances;
IdComputer idComputer;
FactoryConstructor<ManagedClass> factoryConstructor;
```

###Attribute Access
* `knownInstances`: lazy getter
* `idComputer` and `factoryConstructor`: not accessible
 
##Constructor
```java
InstanceManager(IdComputer idComputer, FactoryConstructor factoryConstructor){
    this.idComputer = idComputer;
    this.factoryConstructor = factoryConstructor;
}
```

##Methods
````java
ManagedClass newInstance(Object... args){
    String id = idComputer.compute(args);
    ManagedClass instance = knownInstances.get(id);
    if(instance == null) instance = factoryConstructor.construct(args);
    return instance;
} 
```

