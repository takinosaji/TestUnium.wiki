*An introduction to PageObjects.*

### Table of content

  1. [What is PageObject] (https://github.com/takinosaji/TestUnium/wiki/PageObjects#what-is-pageobject)
  2. [Creating PageObjects] (https://github.com/takinosaji/TestUnium/wiki/PageObjects#creating-your-pageobjects)
     * PageObject Attributes
  3. How to use PageObject

### What is PageObject

PageObject - is one of the core concepts of the framework.
It is an abstraction, which is represented by a class, which plays role as a container of the HTML - elements of certain webpage or it's part. Becides it main contain additional logic to manipulate with this elements.

### Creating your PageObjects

To create PageObject you need to create your class (I advise you to name them according to the described page, for ex. 'LoginPage', 'HomePage', 'ContactDetailsPage' etc.), which extends PageObject class of the framework. 

Have a look at the Example to see what is PageObject:

```c#
   namespace PageObjects
   {
       [Lazy]
       [Name("GitHub main")]    
       [Marker(How = How.XPath, Pattern = "//*[text() = 'Sign up for GitHub']")]
       public class GitHubMainPage : PageObject
       {
           [FindsBy(How = How.XPath, Using = "//*[text() = 'Sign up for GitHub']")]
           public IWebElement SignUpBtn { get; set; }

           public IWebElement StikySignUpBtn()
           {
               return Driver.FindStickyElement(By.XPath("//*[text() = 'Sign up for GitHub']"));
           }
       }
   }
```

At the example we create our PageObject class to describe GitHub MainPage (https://github.com/). To describe elements you