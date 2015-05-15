Defining dependencies in one object only to be propagated to the construction of another object is considered an _anti-pattern_. It usually looks like this:

```java
public class ServiceA {
   // ServiceC is only a dependency because SomeComponent needs
   // it. This is bad practice!
   public ServiceA(ServiceB serviceB, ServiceC serviceC, ...) {
      ...
   }
   ...
   public void someMethod() {
      ...
         new SomeComponent(serviceC) // Propagating serviceC
      ...
   }
   ...
}

public class SomeComponent {
   public SomeComponent(ServiceC serviceC) {
      ...
   }
   ...
}
```

Assuming _serviceC_ is not used anywhere else in _ServiceA_, but only to be used
in the construction of _SomeComponent_, it is not a real dependency and it should not
be defined.

This has several unwanted consequences:
 * _ServiceA_ has to be modified each time the _SomeComponent_ construction changes
 * Dependencies will potentially multiply as each component has to get all the dependencies of constructed components recursively
 * Constructor parameters have to be potentially threaded through multiple layers of constructors

### Using Factories

The solution to the above problem is to abstract the construction of components out into specialized classes, also known as _factories_. Instead of depending on the dependencies of the constructed object, the parent component has to depend only on a factory (or actually a `Supplier`) class that can construct said component:

```java
public class ServiceA {
   public ServiceA(ServiceB serviceB, Supplier<SomeComponent> someComponentFactory, ...) {
      ...
   }

   public void someMethod() {
      ...
         someComponentFactory.get()
      ...
   }
   ...
```

As a `Supplier` is a _functional interface_, it can be implemented using a _lambda expression_. In a JayWire _module_ you would write this the following way:

```java
   public Supplier<SomeComponent> getSomeComponentFactory() {
      return () -> new SomeComponent(getServiceC());
   }

   public ServiceA getServiceA() {
      return new ServiceA(getServiceB(), getSomeComponentFactory(), ...);
   }
```

Now, if the construction of _SomeComponent_ changes, _ServiceA_ does not have to be modified.

### Arity

Sometimes constructing an object involves not only parameters that need to be "injected" (services, other components), but also values needed for the construction of the specific instance. For example, what if _SomeComponent_ is defined this way:

```java
public class SomeComponent {
   public SomeComponent(ServiceC serviceC, String str1, String str2) {
      ...
   }
   ...
}
```

In this case _serviceC_ would need to be injected from JayWire, but both string parameters would have to be given at the construction site. A normal `Supplier` would not fit this case, because it only defines a single `get()` method without parameters.

There are however additional `Supplier` classes defined in JayWire which can infact take parameters, these are the classes `Supplier1` to `Supplier9`, which take 1 to 9 parameters. For the above case, for taking 2 parameters, `Supplier2` is needed, which is defined this way:

```java
public interface Supplier2<P1, P2, T> {
   T get(P1 p1, P2 p2);
}
```

With this _ServiceA_ would be written like this:

```java
public class ServiceA {
   public ServiceA(ServiceB serviceB, Supplier2<String, String, SomeComponent> someComponentFactory, ...) {
      ...
   }

   public void someMethod() {
      ...
         someComponentFactory.get(str1, str2)
      ...
   }
   ...
```

And the definition in a JayWire _module_ would simply be:

```java
   public Supplier2<String, String, SomeComponent> getSomeComponentFactory() {
      return (str1, str2) -> new SomeComponent(getServiceA(), str1, str2);
   }
```

Through these factories all the injected dependencies can be hidden, and all the user-site parameters for the construction can be made explicit.

### Serialization

If the produced factory needs to be serializable, you can use the `makeSerializable` method like this:

```java
   public Supplier2<String, String, SomeComponent> getSomeComponentFactory() {
      return makeSerializable( (str1, str2) -> new SomeComponent(getServiceA(), str1, str2) );
   }
```

The serialization of factories works the same way as the serialization of suppliers described on the [[Serialization]] page. You have to extend the interface `SerializationSupport` to use this method.
