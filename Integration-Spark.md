Spark (http://sparkjava.com/) is a small framework to implement Web Applications.
JayWire's `jaywire-spark` artifact provides integration with this framework by
only needing to use the `SparkModule` class instead of `StandaloneModule`.

By using `SparkModule` the request and session scopes will automatically work. The
module registers the necessary filters on construction.

It is available under following coordinates:

```xml
<dependency>
   <groupId>com.vanillasource.jaywire</groupId>
   <artifactId>jaywire-spark</artifactId>
   <version>1.1.0</version>
</dependency>
```

A possible definition of the Module would look like this:

```java
import static spark.Spark.*;

public class WebModule extends SparkModule {
   ...
   public void addRoutes() {
      super.addRoutes();

      get("/", new HomePage(getUserService()));
      get("/order", new OrderPage(getUserService(), getOrderService()));
      ...
   }
}
```

The main method is then:

```java
public static final void main(String[] args) {
   WebModule module = new WebModule();
   module.addRoutes();
}
```

