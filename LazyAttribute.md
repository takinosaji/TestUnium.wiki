*Introduction to LazyAttribute for PageObjects*.

**[LazyAttribute](https://github.com/takinosaji/TestUnium/blob/master/src/TestUnium/Paging/LazyAttribute.cs)** - is designed for decorating **PageObjects**. 

```cs
    [Lazy]   
    public class SomePage: PageObject
    {
       //Content
    }
```

Specifying this attribute you instruct the framework to suppress checking for presence of elements defined as Markers for particular page at the moment of it creation using _IWebDriver.**GetPage**_ extension methods.

In case of using lazy loading of a page don`t forget to call next method before using it:
```cs
somePage.Load();
```

Please, keep in mind, that you can suppress immediate initialization of property based web elements in your class avoiding specifying this attribute. It may be useful in situation when you want to postpone this initialization only in particular cases without making your **PageObject** completely lazy :) In order to accomplish this just use one of the next _IWebDriver.**GetPage**_ reloads passing _suppressLoad_ to **true**:
```cs
public TPageObject GetPage<TPageObject>(Action<TPageObject> pageTransformAction = null, Boolean supressLoad = false, params By[] markerSelectors);         
public TPageObject GetPage<TPageObject>(Boolean supressLoad);  
public TPageObject GetPage<TPageObject>(Boolean supressLoad, params By[] markerSelectors);           
```

The goal of creating such an opportunity for user is predefined by necessity create instances of your page object classes before related web page will be presented in your browser tab.