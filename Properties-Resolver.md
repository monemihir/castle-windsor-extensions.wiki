There are two ways in which the properties resolver can be used.

* Using a special **IWindsorContainer** implementation (**recommended**)
* Via a castle installer as a kernel subsystem
* As a stand alone properties resolver

### Castle properties xml configuration file

```xml
<castle>
    <properties>
        <strParam>my string</strParam>
        <dblParam>1.0</dblParam>
        <arrParam>
            <array>
                <item>1</item>
                <item>2</item>
            </array>
        </arrParam>
    </properties>
</castle>
```

### Our entity class to instantiate

```csharp
public class MyClass 
{
    public MyClass(string strParam, double dblParam, int[] arrParam) 
    { 
        // code omitted for brevity
    }    
}
```

### Method 1: Using a special **IWindsorContainer** implementation
You can take advantage of the inbuilt special implementation of **IWindsorContainer** which sets up the properties resolver for you automatically. This is the recommended and also the simplest way of initializing the resolver.

```csharp
// usings excluded for brevity

// your main method
public void MainMethod() {
    string configFile = "[path to config file]";

    IWindsorContainer container = PropertyResolvingWindsorContainer(configFile);
    // and that's it!

}

```

### Method 2: Via a castle installer as a kernel subsystem
The advantage of using this method is that you can get the mechanism hooked in as a kernel subsystem enabling you to reuse the generated properties resolver instance across the entire windsor container rather than having to create one on the fly each time across all the installers/facilities et.al.

```csharp
// usings excluded for brevity

// a default castle installer to hook up the properties resolver subsystem
public abstract class CastleInstallerBase : IWindsorInstaller
{
    private readonly string m_configFile;
    protected IPropertyResolver PropertiesResolver;
    
    protected CastleInstallerBase(string configFile)
    {
        m_configFile = configFile
    }
    
    // implements the IWindsorInstaller.Install and provides a hook to 
    // continue registration of other components
    public void Install(IWindsorContainer container, IConfigurationStore store)
    {
        PropertiesSubSystem subSystem = new PropertiesSubSystem(m_configFile);
    
        // add the properties resolver subsystem to the kernel so that it may be
        // reused again later if you reuse the same windsor container
        container.Kernel.AddSubSystem(PropertiesSubSystem.SubSystemKey, subSystem);
        
        // Note that you must access PropertiesSubSystem.Resolver AFTER the sub system
        // has been initialised. As such adding the subsystem to the castle kernel 
        // will automatically initialise it
        PropertiesResolver = subSystem.Resolver;
        Register(container, store);
    }

    // allows registration of components
    protected abstract void Register(IWindsorContainer container, IConfigurationStore store);
}

// notice that you do not need to implement the IWindsorInstaller interface
public class MyMainInstaller : CastleInstallerBase  
{
    public MyMainInstaller(string configFile) : base(configFile) {}
    
    public override void Register(IWindsorContainer container, IConfigurationStore store)
    {
        // properties resolver provides a few utility methods for your ease
        // GetValue(propName)
        // GetValue<T>(propName)
        // GetDependency<T>(propName)
        
        string strParam = PropertiesResolver.GetValue("strParam");
        Dependency arrParam = PropertiesResolver.GetDependency<int[]>("arrParam");
        
        container.Register(Component
            .For<MyClass>()
            .DependsOn(
                PropertiesResolver.GetDependency<double>("dblParam"),
                Parameter.ForKey("strParam").Eq(strParam),
                arrParam
            ));
    }
}

public class MyOtherInstaller : IWindsorInstaller
{
    public void Install(IWindsorContainer container, IConfigurationStore store)
    {
        // extracting the properties resolver subsystem from the windsor container
        PropertiesSubSystem subsystem = 
          (PropertiesSubSystem)container.Kernel.GetSubSystem(PropertiesSubSystem.SubSystemKey);
        
        IPropertyResolver resolver = subSystem.Resolver;
        
        // now proceed with your registrations
    }
}

public class MyMainClass
{
    public void MyMainMethod()
    {
        string configFile = "[path to config file]";
        IWindsorContainer container = new WindsorContainer();
        container.Install(new MyMainInstaller(configFile));
        container.Install(new MyOtherInstaller());

        MyClass obj = container.Resolve<MyClass>();
    }
}
```

### Method 3: As a stand alone properties resolver

```csharp
public class MyMainClass
{
    public void MyMainMethod()
    {
        string configFile = "[path to config file]";
        
        IWindsorContainer container = new WindsorContainer();
        
        // we can get access to a properties resolver by initialising a 
        // properties interpreter for the current castle kernel
        PropertiesInterpreter interpreter = new PropertiesInterpreter(configFile);
        interpreter.ProcessResource(intepreter.Source, container.Kernel.ConfigurationStore, container.Kernel);
        
        IPropertyResolver resolver = interpreter.Resolver;
        
        // you can now use the 'resolver' instance to perform your registrations
        container.Register(Component
            .For<MyClass>()
            .DependsOn(
                resolver.GetDependency<double>("dblParam"),
                Parameter.ForKey("strParam").Eq(strParam),
                arrParam
            ));

        MyClass obj = container.Resolve<MyClass>();
    }
}

```