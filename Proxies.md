A `Proxy` can be thought of as a `Supplier` which controls its life-cycle, and therefore offers more control over a given dependency. A `Proxy` offers a definite start and end time for the usage of a dependency instance, and is in effect similar to an enforced try-with-resources construct. Consider the following:

```java
public class PeopleRepository {
   private Supplier<Connection> connectionSupplier;

   public PeopleRepository(Supplier<Connection> connectionSupplier) {
      this.connectionSupplier = connectionSupplier;
   }

   public void doSomething() {
      Connection connection = connectionSupplier.get();
      ... use connection without closing ...
   }
}
```

Although the above code compiles, it is wrong, because it does not close the connection object it got from the supplier. The code should have used a try-with-resources block, but this is not enforced, so the developer missed it.

If connections are offered through a `Proxy` instead of a `Supplier` this error can be prevented. A `Proxy` would work like this:

```java
public class PeopleRepository {
   private Proxy<Connection> connectionProxy;

   public PeopleRepository(Proxy<Connection> connectionProxy) {
      this.connectionProxy = connectionProxy;
   }

   public void doSomething() {
      connectionProxy.call(connection -> {
         ... use connection without closing ...
      });
   }
}
```
A `Proxy` can "proxy" a call to the specific instance, but it does not offer a `get()` or similar method, so instances can not accidentally "leak" out of the proxy.

To define this dependency, the `ProxySupport` interface can be used when defining the _Module_:

```java
public class MyApplicationModule extends StandaloneModule implements ProxySupport {
   public Supplier<Connection> getPooledConnection() {
      ...
   }

   public Proxy<Connection> getConnectionProxy() {
      return proxy(getPooledConnection()).onAfter(Connection::close);
   }

   public PeopleRepository getPeopleRepository() {
      return singleton(() -> new PeopleRepository(getConnectionProxy()));
   }

}
```

To "convert" a `Supplier` to a `Proxy`, use the `proxy()` method. The resulting `Proxy` object can be configured to perform additional tasks before or after the actual user-supplied logic is through, which in this case is to close the said connection (release it back to pool).

### Auto-Closing Proxy

For proxies that only want to close a resource through the `AutoCloseable` interface, there is a shortcut. This applies to the example above, so the above can be simplified to this:

```java
public class MyApplicationModule extends StandaloneModule implements ProxySupport {
   ...
   public Proxy<Connection> getConnectionProxy() {
      return autoCloseProxy(getPooledConnection());
   }
   ...
}
```
