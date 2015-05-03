All the standard scopes return a serializable _Supplier_ object on `apply()`. Of course `get()` always returns the actual constructed object, so whether that is serializable is controlled by the provider of the implementation.

### Serializable Suppliers

If a dependency is defined this way:

```java
public class SomeWebPage implements Serializable {
   private Supplier<SomeService> someServiceSupplier;

   public SomeWebPage(Supplier<SomeService> someServiceSupplier) {
      this.someServiceSupplier = someServiceSupplier;
   }

   ...
}
```

And then constructed like this in some _module_:

```java
default Supplier<SomeService> getSomeServiceSupplier() {
   return sessionScope( () -> new SomeService(...) );
}

default SomeWebPage getSomeWebPage() {
   return new SomeWebPage(getSomeServiceSupplier());
}
```
Then `SomeWebPage` becomes serializable. The returned `Supplier` instance is by default serializable from all standard scopes. 

### Serialization details

Serialization is achieved by separating the Supplier object from its context, which means the Supplier will not pull the lambda expression with it (the lambda expression does not need to be serializable), nor will it serialize the scope or the module objects. It will just contain some information on how to find the actual Scope and Factory objects, which will all be stored in a static state. The references to these objects will be weak, so they can be garbage collected.

As the supplier is not static and does depend on an actual context, like the actual Scope object, or the Module object, the supplier **can not be sent to another JVM**. It can only be deserialized back to the JVM it originally came from, where the same Scope and Module objects are still present. If not, deserialization will fail with an exception.

