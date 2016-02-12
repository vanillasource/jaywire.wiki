There is no need to explicitly close the `StandaloneModule` as there are no
additional resources that need to be freed. However some services,
such as database connections or pools may need to be closed when the module is no longer
used.

You can use the standard `AutoCloseable` interface to mark your Component or Service
as closeable. The `StandaloneModule` also implements the `AutoCloseable` interface,
and can be closed or used in a try-with-resources construct. You may 
register your Components to be closed together with the Module the following way:

```java
public class MyAppModule extends StandaloneModule {
   public Database getDatabase() {
      singleton(() -> closeWithModule(new ...));
   }   
}
```

The `closeWithModule()` method registers the object instance to be closed together with
the Module. All registered objects will be kept in a list inside the module therefore
will not be garbage collected as long as the module is referenced.

Be sure to register only a controlled amount of instances to the module, preferably
only singleton instances.

Use the try-with-resources construct to be sure to close all the module:

```java
try ( MyAppModule myAppModule = new MyAppModule() ) {
   myAppModule.getMainThread().start();
}
```
