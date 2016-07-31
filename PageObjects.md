*An introduction to PageObjects.*

### Table of content

  1. [What is PageObject] (https://github.com/takinosaji/TestUnium/wiki/PageObjects#what-is-pageobject)
  2. [Creating PageObjects] (https://github.com/takinosaji/TestUnium/wiki/PageObjects#creating-your-pageobjects)
     * [PageObject Attributes] (https://github.com/takinosaji/TestUnium/wiki/PageObjects#used-pageobject-attributes)
  3. How to use PageObject 

### What is PageObject

**PageObject** - is one of the core concepts of the framework.
It is an abstraction, which is represented by a class, which plays role for the container of the HTML elements for certain webpage or it's part. Becides it main contain additional logic to manipulate with this elements.

### Creating your PageObjects

In order to create PageObject you need to define your class (we advise you to name them according to the described page, for ex. 'LoginPage', 'HomePage', 'ContactDetailsPage' etc.), which must be derived from **PageObject class** of the framework. 

*Have a look at the Example to see what is PageObject:*

```cs
   namespace PageObjects
   {
       [Lazy]
       [Name("GitHub main")]    
       [Marker(How = How.XPath, Pattern = "//*[text() = 'Sign up for GitHub']")]
       [Marker(How = How.XPath, Pattern = "//a[text() = 'Sign in']")]
       public class GitHubMainPage : PageObject
       {
           [FindsBy(How = How.XPath, Using = "//*[text() = 'Sign up for GitHub']")]
           public IWebElement SignUpBtn { get; set; }

           public IWebElement StickySignUpBtn()
           {
               return Driver.FindStickyElement(By.XPath("//*[text() = 'Sign up for GitHub']"));
           }
       }
   }
```

At the example we create our **GitHubMainPage class** to describe MainPage (https://github.com/). To describe HTML-elements  you can use:

   * properties - in this way you create a property with IWebElement type and "FindsBy" attribute (with property 'How' -  to define selector name and  'Using' - to put selector String itself)

   * standard methods (if you want to use SeleniumDriver ExpectedConditions methods).

#### Used PageObject Attributes

  * [[Marker] Attribut] (https://github.com/takinosaji/TestUnium/wiki/MarkerAttribute). 
    Marker - is an unique web-page element, that we are looking on the page when create an instance of our PageObject       class, to check that needed page is uploaded. We can put several Markers in the one PageObject class. If we don't use this attribute, than after creating an instance of our PageObject it's desirable to have and to call another method, verifying page is uploaded.
  * [[Name] Attribut] (https://github.com/takinosaji/TestUnium/wiki/NameAttribute) - sets an unique name of our PageObject, that will be used by the framework. If we don't use this attribute in our PageObject class, than default name will be the same, as the name of the PageObject class.
  * [[Lazy] Attribut] (https://github.com/takinosaji/TestUnium/wiki/LazyAttribute) - lets us to create an instance of the PageObject, without checking for presence of elements defined as Markers.