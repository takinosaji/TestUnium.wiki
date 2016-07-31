*Introduction to MarkerAttribute for PageObjects.*

**[MarkerAttribute ](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Paging/MarkerAttribute.cs)** - is designed for decorating **PageObjects**. 

Specifying this attribute you instruct the framework to check for presence of elements defined as Markers for particular page at the moment of it creation using _IWebDriver.**GetPage**_ extension methods.

We can decorate  one PageObject class with several Markers attributes. If we don't use this attribute, than after creating an instance of our PageObject it's desirable to have and to call another method, to verify that exactly needed page is uploaded.