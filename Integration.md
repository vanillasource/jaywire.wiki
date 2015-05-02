JayWire provides the `StandaloneModule` by default which can be used to wire
components together for a standalone program, providing some integration with its 
environment. For example singleton and thread scopes work, but request and session scopes don't, since those would have to depend on some web framework. However, because all scopes are just normal objects these scopes can be replaced/adapted to integrate with the environment they are in.

Since all _modules_ (or _module framgents_) are usually written as interfaces (see [[Modularisation]] why that is the case), it is easy to provide an environment-specific implementation of the used scopes later, at the top of the module hierarchy.

### Providing alternative Scope implementations

At the top of the module hierarchy, methods for the different scopes can be simply overridden to provide customized / alternative scope implementations like this:

```java
public class MyAppModule extends StandaloneModule implements ModuleA, ModuleB, ModuleC {
   private Scope singletonScope = new MyCustomSingletonScope();

   @Override
   public Scope getSingletonScope() {
      return singletonScope;      
   }
}
```
This way all modules that use singleton scope will use the provided one automatically.

### Controlling the default Request and Session Scopes

The default request and session scopes both have manual `open()` and `close()` methods to control when a request or session is activated or deactivated. Both scopes are in the thread-local scope, so they hold at most one active request and one active session.

To provide an integration with some web framework, you can subclass the `StandaloneModule` and extend it with listeners, handlers or call-backs to call these methods from the chosen web framework. For example the Spark integration looks like this:

```java
public class SparkModule extends StandaloneModule {
   public class SparkModule() {
      Spark.before((request, response) -> {
         getRequestScope().open();
         ...
      }); 
      Spark.after((request, response) -> {
         getRequestScope().close();
      }); 
   }
}
```

The _before_ and _after_ callbacks are called by Spark automatically before and after a request is handled, so it is perfect for opening and closing the request scope. Remember: the request scope is in thread-local scope already, so multiple requests can be processed (if they are handled on the same thread).

### Existing integrations

Please check the wiki for existing integrations.
