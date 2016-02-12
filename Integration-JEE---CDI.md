The `jaywire-ee` project provides complete, two-way integration with "standard"
Java Enterprise (CDI) containers, supporting session and request scopes and
closing registered objects on application shutdown.

This integration means, that Beans defined through CDI annotations can be used
in JayWire modules, and Beans exported explicitly from JayWire modules can be
injected into normal CDI beans.

### Exporting Beans

```java
@ApplicationScoped
public class ApplicationModule extends EnterpriseModule {
   public Supplier<User> getUser() {
      return sessionScope(() -> new User("Guest"));
   }

   @Override
   protected void registerBeans() {
      beanClass(User.class).withName("user").toSupplier(ApplicationModule::getUser);
   }
}
```

The integration is triggered through using the Module implementation
`com.vanillasource.jaywire.ee.EnterpriseModule` and annotating the resulting
Module with `ApplicationScoped`.

In this example `User` is a session scoped object defined in JayWire. This
object is exported using the overridden `registerBeans()` method. Exported
objects support all normal CDI features like qualifiers, names and stereotypes
through different chained method calls (see API for details).

The `User` is exported with name, so it can be used for example in JSF pages:

```xml
The user of the current session is: #{user.name}
```

All objects are exported using all classes and interfaces extended and
implemented by the class given in the `beanClass` call.

### Exporting Syntax

All exports begin with the call `beanClass` and end with either `toObject` or `toSupplier`. In between the following specifications are allowed:

```java
.withName(name); // For specifying CDI bean names
.withQualifier(annotation); // May be called multiple times to define CDI Qualifiers
.withStereotype(stereotypeClass); // May be called multiple times to define CDI Stereotypes
.alternative(); // Mark bean as 'alternative'
```

### Using CDI Beans in the main Module

As the module itself is a CDI Bean, the normal `Inject` annotation works to pull CDI Beans.




