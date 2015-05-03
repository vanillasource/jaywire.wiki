Scopes are a mechanism by which the instantiation of objects is controlled. Each
scope controls instantiation based on the _kind_ of object to create. 

JayWire implements the usual scopes:

* Dedicated / Dependent scope
* Singleton scope
* ThreadLocal scope
* Request scope
* Session scope

### Static scopes

An object is in a static scope if the object instance can not change after the injection
and is therefore not dependent on any external states.

#### Dedicated objects

To always create a new object each time it is requested as a dependency, simply write
a method into the _Module_ that instantiates an object:

```java
public MyService getMyService() {
   return new MyServiceImpl(...dependencies...);
}
```

This method will always return a new (dedicated) instance of _MyService_. In CDI this
is called "Dependent" scope.

#### Singleton objects

Singleton objects are only created once (for each _kind_) inside a _Module_ instance, and then the same
instance is returned on subsequent calls. They are garbage collected together with the
_Module_ object.

```java
public Database getDatabase() {
   return singleton(() -> new DatabaseImpl(...dependencies...));
}
```

Note, that the _singleton()_ method takes a _Factory<T>_ parameter, which can be
implemented using a _Lambda_ expression. This factory will
only be used once to create an object, and then will be re-used only as a key which carries which _kind_ of object it would produce.

Note that the default _Factory<T>_ takes the class of the factory itself
as the _kind_ of object to create. This is usually what you want, however
if you want to reuse the same factory class you might have to override the
`getKind()` method to return an identifier of the _kind_.

### Dynamic scopes

Sometimes dependencies are not static, but depend on some external workflow
boundaries. For example a singleton service may depend on a session scoped
service/object. In this case the singleton service must be able to get
the _current_ session scope object instance for the currently active session.

To define such a dependency in a service, one can use the standard Java Supplier interface:

```java
import java.util.function.Supplier;

public class UserService {
   private Supplier<User> currentUserSupplier;

   public UserService(Supplier<User> currentUserSupplier) {
      this.currentUserSupplier = currentUserSupplier;
      ...
   }
   ...

   // A usage of the supplied current user
   public String getCurrentUserName() {
      return currentUserSupplier.get().getName();
   }
}
```

That means the service explicitly expects the instance of the User object to change between
calls, so it always goes through the supplier to get it.

Other frameworks often hide this fact by using a _Proxy_ object that looks exactly
like a _User_, and seemingly inject a _User_, although in reality they make this lookup
nonetheless.

#### Thread locals

Thread local scoped objects will only be instantiated once for a Java Thread, they are garbage
collected together with the thread.

```java
public Supplier<Profiler> getProfilerSupplier() {
   return threadLocal(() -> new Profiler(...dependencies...));
}
```

#### Request scope

Request scope is usually used in web contexts to delimit one user request. The
default implementation in the `StandaloneModule` works by providing an
`open()` and `close()` methods on the scope object (that can be access through the
`getRequestScope()` method in the _Module_) that has to be manually called to delimit one
request. Please visit the [[Integration]] section to see how it integrates
with existing web frameworks.

```java
public Supplier<User> getUserSupplier() {
   return requestScope(() -> new User(...dependencies...));
}
```

#### Session scope

The session scope is also usually used in web contexts. The default implementation
must be manually controlled with `open()` and `close()` methods. Please visit
the [[Integration]] page to see how it integrates with existing frameworks.

```java
public Supplier<User> getUserSupplier() {
   return sessionScope(() -> new User(...dependencies...));
}
```




