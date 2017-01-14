Manages instances of a class by the usage of generics.

The generic used, `ManagedClass` should be of the class that will contain a static instance of this object and that delegates the responsibility of instance management to `InstanceManager`. 

The managed class should also pass an implementation of [FactoryConstructor](FactoryContructor) adjusted to it's needs.

##Attributes
```java
Map<String, ManagedClass> knownInstances;
FactoryConstructor<ManagedClass> factoryConstructor;
```

###Attribute Access
* `knownInstances`: lazy getter
* `factoryConstructor`: getter and setter
 
##Constructor
```java
InstanceManager(FactoryConstructor factoryConstructor){
    this.factoryConstructor = factoryConstructor;
}
```

##Methods
````java
ManagedClass newInstance(Object... args){
    String id = factoryConstructor.computeId(args);
    ManagedClass instance = knownInstances.get(id);
    if(instance == null){
        instance = factoryConstructor.construct(args);
        knownInstances.put(id, instance);
    }
    return instance;
} 
```

##Usages

Instancing an [Item](Item):
```java
Item item;
FactoryConstructor<Item> itemConstructor = new FactoryConstructor<Item>{
    @Override
    public Item construct(Object args...){
         return new Item(args);
    }

    @Override
    public String computeId(Object args...){ 
         //This is dependant on implementation
         return args[0]; 
    }
}

InstanceManager manager = new InstanceManager(itemConstructor);
item = manager.newInstance("Some item name");
```

