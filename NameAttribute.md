*Introduction to NameAttribute for PageObjects.*

**[NameAttribute](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Paging/NameAttribute.cs)** - is designed for decorating **[PageObjects](https://github.com/takinosaji/TestUnium/wiki/PageObjects)**. 

```cs
    [Name("Custom name 1234#!"]   
    public class SomePage: PageObject
    {
       //Content
    }
```

Specifying this attribute you sets an unique name of certain PageObject, that will be used inside the framework. For instance when markers defined for a particular PageObject won't be found the framework will throw explanatory exception with pointing to the name of PageObject where error was occurred. 

If you don't use this attribute in our PageObject class, than default name will be the same, as the name of the PageObject class.