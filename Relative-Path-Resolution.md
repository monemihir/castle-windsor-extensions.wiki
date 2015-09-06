There are two ways in which the relative path sub dependency resolver can be used.

* Using the inbuilt relative path facility **(recommended)**
* Manually registering the sub dependency resolver with the kernel

Although both methods are relatively painless to setup, adding settings through a facility is more inline with extending castle windsor functionality.

## Summary
In order to hook in the functionality you must specify the **pathType** attribute in your property xml node. The available path types are:

* Absolute
* Relative
* Virtual
* Uri

**Note**: An important thing to note is that when the paths are resolved, the base path used to make the relative path into it's absolute equivalent is always the location of the **Castle.Windsor.Extensions.dll** file which will normally be located in the **bin** folder of your application.

**Example**:
Let's say your folder structure looks as follows on the **C:** drive
```
- MyApplication
    - bin
        - System.Web.dll
        - Castle.Windsor.dll
        - Castle.Core.dll
        - Castle.Windsor.Extensions.dll
        - ... (other assemblies)
    - etc
        - config.ini
        - sample.config
    - conf
        - setting.config
```
Then, when the paths are converted from relative to absolute they will always be relative to "**C:\\MyApplication\\bin**".
### Castle properties xml configuration file
```xml
<castle>
    <properties>
        <pathParam pathType="relative">..\etc\config.ini</pathParam>
        <pathArrParam pathType="relative">
            <array>
                <!-- this item specifies it's path type, therefore this will override the
                     path type specified by it's parent -->
                <item pathType="virtual">../conf/setting.config</item>  
                
                <!-- this item does not specify any path type, therefore the path type obtained 
                     from it's parent will be used which in this case is 'relative' -->
                <item>..\etc\sample.config</item>
            </array>
        </pathArrParam>
    </properties>
    <components>
        <component name="MyClass"
                   type="MyClass, MyClass">
            <parameters>
                <pathParam>#{pathParam}</pathParam>
                <pathArrParam>#{pathArrParam}</pathArrParam>
            </parameters>
        </component>
    </components>
</castle>
```

### Our entity class to instantiate
```csharp
public class MyClass
{
    public MyClass(string pathParam, string[] pathArrParam)
    {
        // code omitted for brevity
    }
}
```

### Method 1: Using the inbuilt relative path facility
```csharp
// usings omitted for brevity

public class MyMainClass
{
    public void MyMainMethod()
    {
        string configFile = "[path to config file]";
        IWindsorContainer container = new WindsorContainer(configFile);
        
        // now add the relative path facility
        container.AddFacility(new RelativePathFacility());
        
        MyClass obj = container.Resolve<MyClass>();
        
        // obj.PathParam = C:\MyApplication\etc\config.ini
        // obj.PathArrParam[0] = C:\MyApplication\conf\settings.config
        // obj.PathArrParam[1] = C:\MyApplication\etc\sample.config
    }
}
```

### Method 2: Manually registering the sub dependency resolver with the kernel
```csharp
// usings omitted for brevity

public class MyMainClass
{
    public void MyMainMethod()
    {
        string configFile = "[path to config file]";
        IWindsorContainer container = new WindsorContainer(configFile);
        
        // now add the relative path sub dependency resolver
        container.Kernel.Resolver.AddSubResolver(new RelativePathSubDependencyResolver(container.Kernel));
        
        MyClass obj = container.Resolve<MyClass>();
        
        // obj.PathParam = C:\MyApplication\etc\config.ini
        // obj.PathArrParam[0] = C:\MyApplication\conf\settings.config
        // obj.PathArrParam[1] = C:\MyApplication\etc\sample.config
    }
}
```
