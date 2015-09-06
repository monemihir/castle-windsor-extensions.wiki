Custom type converters are created by extending the **AbstractTypeConverter** class provided by castle windsor

### Castle xml configuration file
```xml
<castle>
    <properties>
        <name>Mihir</name>
        <age>30</age>
        <gender>M</gender>
    </properties>
    <components>
        <component name="MyClass"
                   type="MyClass, MyClass">
            <parameters>
                <person>
                    <name>#{name}</name>
                    <age>#{age}</age>
                    <gender>#{gender}</gender>
                </person>
            </parameters>
        </component>
    </components>
</castle>
```

### Our entity class to instantiate
```csharp
public class MyClass
{
    public MyClass(Person person)
    {
        // code omitted for brevity
    }
}
```

### A typical custom type converter using the DefaultConverter class
```csharp
// usings omitted for brevity

public class PersonTypeConverter : AbstractTypeConverter
{
    public override bool CanHandleType(Type type)
    {
        return type == typeof (Person);
    }
    
    public override object PerformConversion(IConfiguration configuration, Type targetType)
    {
        // this is where you will instantiate the DefaultConverter class
        var converter = new DefaultConverter(configuration.Children, Context);
        string name = converter.Get<string>("name");
        int age = converter.Get<int>("age");
        char gender = converter.Get<char>("gender");
        
        return new Person(name, age, gender);
    }
}
```

### Finally our main class
```csharp
public class MyMainClass
{
    public void MyMainMethod()
    {
        string configFile = "[path to config file]";
        IWindsorContainer container = new WindsorContainer(configFile);
        
        IConversionManager manager =
            (IConversionManager)container.Kernel.GetSubSystem(SubSystemConstants.ConversionManagerKey);
        
        // add out custom type converter to the mix
        manager.Add(new PersonTypeConverter());

        // now we resolve our object
        MyClass obj = container.Resolve<MyClass>();
        
        // obj.Person will be created using the PersonTypeConverter that we registered which 
        // inturn uses the DefaultConverter provided by our library
    }
}
```