*An introduction to customization of Selenium WebDriver.*

**WebDriver** attribute - it is the customization attribute for *Selenium WebDriver*, that allows you to set up any options and capabilities for driver while creating WebDriver instance.

By default **TestUnium** framework has a lots of build-in customizers (which allows you to run tests in FireFox browser) and provides you with basic customization of Selenium WebDriver, so, if you want to use your own WebDriver, you should create custom *WebDriver* attribute.

In order to create WebDriver attribute you need to define a new class, which must be derived from [`WebDriverAttribute`] (https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium.Selenium/WebDriving/WebDriverAttribute.cs) class . 
Have a look at the example of **WebDriver attribute** class:

```cs
 public class CustomDriverAttribute : WebDriverAttribute
    {
        public override void Customize(WebDriverDrivenTest context)
        {
            var settings = context.SettingsOfType<CustomSettings>();
            switch (context.Browser)
            {
                case Browser.Firefox:
                    context.Driver = GetFirefoxDriver();
                    break;
                case Browser.Chrome:
                    var options = new ChromeOptions();
                    options.AddArgument("no-sandbox");
                    context.Driver = new ChromeDriver(settings.ChromeDriverPath, options);
                    break;
                case Browser.InternetExplorer:
                    var optionsIe = new InternetExplorerOptions();            
                    context.Driver = new InternetExplorerDriver(
                            InternetExplorerDriverService.CreateDefaultService(settings.IeDriverPath), optionsIe);
                    break;
                default:
                    context.Driver = GetFirefoxDriver();
                    break;
            }

            context.SmallWait = new WebDriverWait(context.Driver, TimeSpan.FromSeconds(3));
            context.MediumWait = new WebDriverWait(context.Driver, TimeSpan.FromSeconds(10));
            context.LongWait = new WebDriverWait(context.Driver, TimeSpan.FromSeconds(30));
        }

        public IWebDriver GetFirefoxDriver()
        {
            var ffBinary = new FirefoxBinary("C:\\Program Files\\Mozilla Firefox\\firefox.exe");
            var firefoxProfile = new FirefoxProfile();
            return new FirefoxDriver(ffBinary, firefoxProfile);
        }
    }
```

## Instantiation of Web driver

In order to initialize CustomDriverAttribute, that will be used in the Tests you should declare an attribute before every *Test Class*:

```cs
[CustomDriver] // [CustomDriver] == [CustomDriverAttribute]
public class SomeTest : BaseTest
    {
        [Fact]
        public void TestLogin()
        {
           ...                  
        }
    }
```

You can use default WebDriver initialization parameters, if you don't declare any WebDriver attribute.

Browser to use may be configured also via DefaultBrowser attributes:
```cs
[DefaultBrowser(Browser.Chrome)] //If the browser is not defined from the outside.
[ForbiddenBrowsers(Browser.InternetExplorer)]
 public class CustomTestSuite : TestBase
    {
    ///your code here.      
    }
```