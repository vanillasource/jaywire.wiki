The Wicket integration enables the request and session scopes to be used
with Wicket. In addition the Module automatically closes when the Wicket
*Application* is destroyed.

It is available under the following Maven coordinates:

```xml
<dependency>
   <groupId>com.vanillasource.jaywire</groupId>
   <artifactId>jaywire-wicket</artifactId>
   <version>1.0.3</version>
</dependency>
```

This library contains the Module implementation `WicketModule`. To use a
`WicketModule`, the Wicket Application needs to call the `init()` method
of the Module, and needs to replace the default *PageFactory* with the
one provided by the Module:

```java
public class Application extends WebApplication {
   private AppModule module = new AppModule(); // This is your Module

   ...

   @Override
   public void init() {
      ...
      module.init(this);
   }

   @Override
   public IPageFactory newPageFactory() {
      return module.getPageFactory();
   }

   ...
}
```

#### Injecting non-bookmarkable Pages

In Wicket there are two types of Pages. Non-bookmarkable pages are the
ones where the control is forwarded to an explicitly constructed page:

```java
public class CustomComponent extends Component {
   ...

      setResponsePage(new SomePage(a, b));
   ...
}
```

Here `SomePage` is not bookmarkable, since it is taking two parameters (_a_, and _b_) explicitly from
the processing of the current page, so it has some non-reproducable state. Let's
assume that `SomePage` also needs some services that need to be injected. In this
case, you can define the following method in your Module:

```java
   ...
   public Database getDatabase() {
      return singleton(...);
   }

   public Supplier2<A, B, SomePage> getSomePageFactory() {
      return makeSerializable((a,b) -> new SomePage(getDatabase(), getUserService(), a, b);
   }

   public CustomComponent getCustomComponent() {
      return new CustomComponent(getSomePageFactory());
   }
   ...
```

The custom component would then look like this:

```java
public class CustomComponent extends Component {
   private Supplier2<A, B, SomePage> somePageFactory;

   public CustomComponent(Supplier2<A, B, SomePage> somePageFactory) {
      this.somePageFactory = somePageFactory;
   }
   ...

      setResponsePage(somePageFactory.get(a, b));
   ...
```

In short, the injected service constructor becomes invisible to the `CustomComponent`, it only
knows to forward the parameters that it needs to know about.

Please also note that wicket serializes the pages usually (if it's a stateful page), so all the
injected factories and services need to be serializable. Have a look at the [[Serialization]] and [[Propagating Dependencies]] pages.

#### Bookmarkable Pages

Bookmarkable pages are the ones Wicket can instantiate itself. These take either no
parameters on the constructor, or only a single *PageParameters* parameter. These
are referred to this way:

```java
   ...
   setResponsePage(SomePage.class);
   ...
```

They inherit no state from the forwarding component, but they might have dependencies
that need to be injected. These pages need to be explicitly registered with JayWire
the following way:

```java
public class AppModule extends WicketModule {
   ...
   @Override
   protected void registerPages() {
      addPage(SomePage.class, pageParameters -> new SomePage(getDatabase()));
   }
}
```

This way Wicket can instantiate the page on demand with all the dependencies given
as specified explicitly. The construction of the page can ignore the page parameters
if it chooses to.

#### Note on Wicket Best Practices

Using component factories is not considered best practice by Wicket
(http://ci.apache.org/projects/wicket/guide/7.x/guide/bestpractices.html#bestpractices_12),
because using components usually relies on sub-classing and customizing which can not be done
if the component is coming from a factory (instead Wicket recommends reflection-based injection).

However, there is a distinction (with a certain grey-area of course) between components that are
generic enough that real functionality comes through sub-classing (like Buttons, Events, etc.),
and components that already have specific functionality. The former components usually don't need
any specific services, since they receive their function externally (sub-classing or models),
and therefore can be instantiated. The latter components (like Pages themselves) are usually
self-contained and therefore don't need to be sub-classed. Having a factory for these should not
result in any inconvenience.


