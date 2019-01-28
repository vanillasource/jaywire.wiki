The `jaywire-android` module provides classes to integrate JayWire with Android apps.

Integration means that dependencies defined through the standard JayWire way can be injected easily (and without magic) into `Activity` and other classes.

Currently only the singleton-scope is supported by binding to the `Application` class.

### Application

As Android does not offer control over object instantiation, traditional object-oriented principles, like constructor injection, can not be applied. Instead JayWire uses public fields directly to set needed dependencies. This is sufficiently easy to understand, test and manage, without breaking any Android idioms or resorting to magic.

All injections are defined in an `Application` subclass. Create a proper subclass, like in the following example:

```java
public class MyApplication extends JaywireApplication {
   ...
   @Override
   public void onInject() {
      inject(MainActivity.class).with(main -> {
         main.database = getDatabase();
         main.emailServer = getEmailServer();
      });
   }
}
```

This `Application` instance needs to extend the `JaywireApplication` class, and has to override the `onInject()` method. In this method, injections are defined by calling the `inject()` method with the class that needs injection. The `with()` chained method call receives the instance that needs injecting, in which the injection is just assigning the proper dependencies into the public fields of the object. The dependencies are defined the usual JayWire way elsewhere (in another module) or directly in the `MyApplication`.

### Activity

Use injected dependencies in an activity this way:

```java
public class MainActivity extends AppCompatActivity
         implements JaywireActivity {
   public Database database;
   public EmailServer emailServer;

   @Override
   public void onCreate(Bundle bundle) {
      super.onCreate(bundle);
      injectDependencies();
   }
}
```

There are 3 things to note:
 * Implement the `JaywireActivity` interface
 * Make dependencies `public` to be able to assign them from `MyApplication`
 * Call `injectDependencies()` in `onCreate()`

### Testing

The `injectDependencies()` method does not do anything if the context does not contain the `JaywireApplication`. This happens normally when test-frameworks do not provide the custom `Application` to the tested object.

This enables simply setting the public fields manually in the test setup phase.
