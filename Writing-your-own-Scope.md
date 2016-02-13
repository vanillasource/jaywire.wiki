Scopes are not some magic infrastructure of JayWire (although they can become complicated), they are normal objects that are available in _modules_ the same way dependencies are, and are themselves usually singletons. You don't have to define Scopes the same way JayWire does, but you can save some work with reusing the same concepts.

### Writing the Scope object

A Scope is an object that controls the instantiation of other objects in some way. A Scope has full control over when or how many times to instantiate an object. For example a singleton scope instantiates every _kind_ only once, but a session scope instantiates a new object for each session it encounters.

A Scope is defined as follows:

```java
public interface Scope {
   <T> T get(Factory<T> factory);

   default <T> Supplier<T> apply(Factory<T> factory) {
      return () -> get(factory);
   }
}
```

The `get()` method is supposed to return an instance that has the semantics of the scope. Whether that instance was cached, or created by invocation of the factory is left to the Scope. The convenience method `apply()` applies the logic of the `get()` to the provided factory and returns a _Supplier_ which can be used as a shortcut to get objects without the factory.

The `Factory<T>` is defined as:

```java
public interface Factory<T> extends Supplier<T> {
   T get(); // This comes from the Supplier

   default Object getKind() {
      return getClass().getName();
   }   
}
```

The `get()` method should always return a completely new instance. The `getKind()` method returns an object that can be used to identify which _kind_ of object the factory creates. Note that all the default scopes control instantiation based on the _kind_, for example a singleton creates only 1 instance of each _kind_. The _kind_ object should implement `equals()` and `hashCode()` properly.

### Writing a support interface

If you provide your own Scope, you should provide a way for others to depend on your scope. This is done by providing a "support interface", the following way:

```java
public interface MySpecialScopeSupport {
   Scope getMySpecialScope();

   default <T> T my(Factory<T> supplier) {
      return getMySpecialScope().get(supplier);
   }
}
```

Please visit the [[Modularisation]] page to find out why this is useful.

Note that in addition to a method that can provide your scope object, there is a convenience method defined called `my()`, so people can use your scope more easily.

### Providing the Scope

So now there are _modules_ that use the _MySpecialScopeSupport_, you only have to implement the `getMySpecialScope()` at the top of the module hierarchy. For this, you have to instantiate your implementation using one of the already existing scopes, like this:

```java
public interface MySpecialScopeModule extends MySpecialScopeSupport, SingletonScopeSupport {
   @Override
   default Scope getMySpecialScope() {
      return singleton( () -> new MySpecialScopeImpl(...) );
   }
}
```

You can then _mixin_ this module interface at the top module, like this:

```java
public class MyAppModule extends SparkModule implements MySpecialScopeModule, ServiceModule, WebModule, ... {
}
```
### Serialization

To make your Scope serialization compatible, meaning to make the `Supplier` object returned by `apply()` serializable, you just have to use the `makeSupplierSerializable()` method from the `SerializationSupport` interface. This method wraps the scope and returns another scope in which the `apply()` method returns a special Supplier implementation that stores its captured parameters statically, and references them only indirectly so as to avoid pulling them into the serialization process.

```java
public interface MySpecialScopeModule extends MySpecialScopeSupport, SingletonScopeSupport, SerializationSupport {
   @Override
   default Scope getMySpecialScope() {
      return singleton( () -> makeSupplierSerializable(new MySpecialScopeImpl(...)) );
   }
}
```


For more information please visit [[Serialization]].
