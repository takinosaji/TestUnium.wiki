*Introduction to NameAttribute for PageObjects.*

**[NameAttribute](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Annotating/NameAttribute.cs)** - is designed for decorating **[Steps](https://github.com/takinosaji/TestUnium/wiki/Steps)**, **[PageObjects](https://github.com/takinosaji/TestUnium/wiki/PageObjects)** and enriching it representation state. 

```cs
    [Name("Custom PageObject name 1234#!"]   
    public class SomePage: PageObject
    {
       //Content
    }

    [Name("Custom Step name 1234#!"]   
    public class SomePage: ExecutableStep
    {
       //Content
    }
```

Specifying this attribute you sets an unique name for a certain page object type. This name will be used inside the framework. For instance when markers defined for a particular PageObject won't be found the framework will throw explanatory exception with pointing to the name of Step or PageObject where error was occurred. 

By default, if you don't use this attribute on your Step or PageObject class, actual class name will be used.

Please, keep in mind that name of your page object isn't stored in a class. When framework needs to retrieve the name it performs attribute discovering operations at runtime.