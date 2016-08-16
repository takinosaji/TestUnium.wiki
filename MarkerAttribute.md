*Introduction to MarkerAttribute for PageObjects.*

**[MarkerAttribute](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium.Selenium/WebDriving/Paging/MarkerAttribute.cs)** - is designed for decorating **PageObjects**. 

```cs
    [Marker([[How] How], [[Pattern] String])]
    [Marker([[How] How], [[Pattern] String])]
    public class YourPage: PageObject
    {
        // content
    }
```

By specifying this attribute you are instructing the framework to check for presence of elements defined as **Markers** for particular page at the moment of it creation using _IWebDriver.**GetPage**_ extension methods.

You can decorate your class with several MarkersAttributes as it is shown on example. 