Scopes are a mechanism by which the instantiation of objects is controlled. Each
scope may only have at most one instance of any given _kind_ of class. 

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

Singleton objects are only created once inside a _Module_ instance, and then the same
instance is returned on subsequent calls. They are garbage collected together with the
_Module_ object.

```java
public Database getDatabase() {
   return singleton(() -> new DatabaseImpl(...dependencies...));
}
```

Note, that the _singleton()_ method takes a _Supplier<T>_ parameter, which can be
implemented using a _Lambda_ expression. This is essentially a factory which will
only be used once to create an object, and then will be used as a key to identify
the created object.

Note also, that the actual Supplier class will be used as key, therefore
**you may not reuse the same Supplier class in other scopes**, or else
those other methods will also return the same singleton instance. To avoid
problems, just write a new Lambda expression for each usage.

### Dynamic scopes

Sometimes dependencies are not static, but depend on some external workflow
boundaries. For example a singleton service may depend on a session scoped
service/object. In this case the singleton service must be able to get
the _current_ session scope object instance for the currently active session.

To define such a dependency in a service, one can use the standard Java Supplier interface
again:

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
the same way.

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
default implementation in the _Standalone Module_ works by providing an
_open()_ and _close()_ method on the scope object (that can be access through the
_getRequestScope()_ method in the _Module_) that has to be manually called to delimit one
request. Please visit the [[Integration]] section to see how it integrates
with existing web frameworks.

```java
public Supplier<User> getUserSupplier() {
   return requestScope(() -> new User(...dependencies...));
}
```

#### Session scope

The session scope is also usually used in web contexts. The default implementation
must be manually controlled with _open()_ and _close()_ methods. Please visit
the [[Integration]] page to see how it integrates with existing frameworks.

```java
public Supplier<User> getUserSupplier() {
   return sessionScope(() -> new User(...dependencies...));
}
```




