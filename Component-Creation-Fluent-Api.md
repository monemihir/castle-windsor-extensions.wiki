Inline with the fluent API provided by the original Castle Windsor library via the `Component` class, we also provide a thin fluent API for creating components which are able to resolve properties prior to registration of the component with the Castle kernel.

Enter `PropertyResolvingComponent`.

The only method exposed by this class is the `For<Type>` method which is your starting point for creating components.

### All API methods available
* `Forward(IEnumerable<Type>)`
* `ImplementedBy<Type>()`
* `AddDescriptor(IComponentModelDescriptor)`
* `WithName(string)`
* `WithLifestyle(LifestyleType)`
* `DependsOnConfigProperties(IDictionary<string,string>)`
* `DependsOnProperties(ResolvableProperty[])`

