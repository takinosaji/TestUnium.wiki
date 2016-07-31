*Introduction to LazyAttribute for PageObjects*.

**LazyAttribute** - is designed for decorating **PageObjects**. Specifying this attribute you instruct the framework to suppress checking for presence of elements defined as Markers for particular page at the moment of it creation: 
```cs
 var somePage = Driver.GetPage<SomePageType>();
```