*Introduction to MarkerAttribute for PageObjects.*

**[MarkerAttribute](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium.Selenium/WebDriving/Paging/MarkerAttribute.cs)** - is designed for decorating **PageObjects**. 

```cs
    [Marker(How = How.XPath, Pattern = "//*[text() = 'Some Text']")]
    [Marker(How = How.CssSelector, Pattern = "#someUniqueId")]
    public class YourPage: PageObject
    {
        // content
    }
```

By specifying this attribute you are instructing the framework to check for presence of elements defined as **Markers** for particular page at the moment of it creation using _IWebDriver.**GetPage**_ extension methods.

At the same time multiple reloads of framework IWebDriver.**GetPage**_ extension methods allow you skip loading of markers and property based _WebElements_ to your page at the moment of instantiation of the object. Use 
```cs
       public TPageObject GetPage<TPageObject>(Boolean suppressLoading)
       public TPageObject GetPage<TPageObject>(Boolean suppressLoading, params By[] markerSelectors)
```
methods with passing **true** to _supressLoading_ parameter to archive such behavior.

You can decorate your class with several MarkersAttributes as it is shown on example. 