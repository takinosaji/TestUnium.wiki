*Introduction to LazyAttribute for PageObjects*.

**[LazyAttribute](https://github.com/takinosaji/TestUnium/blob/master/src/TestUnium/Paging/LazyAttribute.cs)** - is designed for decorating **PageObjects**. 

Specifying this attribute you instruct the framework to suppress checking for presence of elements defined as Markers for particular page at the moment of it creation using _IWebDriver_ extension methods: 
```cs 
var somePage = Driver.GetPage<SomePageType>();
```

In case of using lazy loading of a page don`t forget to call next method before using it:
```cs
somePage.Load();
```

Please, keep in mind, that you can suppress immediate initialization of property based web elements in your class avoiding specifying this attribute. It may be useful in situation when you want to postpone this initialization only in particular cases without making your **PageObject** completely lazy :)

The goal of creating such an opportunity for user is predefined by necessity create instances of your page object classes before related web page will be presented in your browser tab.