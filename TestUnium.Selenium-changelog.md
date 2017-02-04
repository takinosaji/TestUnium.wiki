##v. 1.0.12##
###Changes to existing features###
- TestUnium.Selenium is moving from **Ninject** to **Castle Windsor** in regards to **IoC** framework of choice. Thus several public classes related to dependency injection inside framework changed their names. Since that parts are not well documented yet list of changed code entities wont be stated here.
###New features###
- `IBrowserGetter` interface and base implementations were added. When resolved from test class `WebDriverDrivenTest.Container` it's _GetBrowser()_ method will return value of `Browser` property of principal test class.

##v. 1.0.11##
###Bug fixes###
- Bug with null `ISettings Settings` reference in **PageObject** class was fixed.

##v. 1.0.10##
###New features###
- Now NuGet package with module is available for wide range of target frameworks: **.Net 4.5 / 4.5.1 / 4.5.2 / 4.6 / 4.6.1**.
 - Geckodriver was added to repository for demo projects.

###Changes to existing features###
- **TestUnium.Selenium.Settings.WebSettings** class was extended with `Browser Browser` property.
- Signature of **IScreenshotMaker.MakeScreenshot** method was changed now it returns _[String]_ path of saved screenshot file.
- StepModule **TestUnium.Selenium.Stepping.Modules.MakeScreenshotOnFailure** now modifies output in case of occurrence of exceptions by rethrowing new **ScreenshotSavedException** with consuming actual exception as inner exception with adding of screenshot file path in exception message.

##v. 1.0.8##
###Changes to existing features###
- Target version of _.NET_ framework was changed to v. 4.5.
- StepModule **TestUnium.Selenium.Stepping.Modules.MakeScreenshotOnFailure** has become reusable. Besides screenshot saving pattern was changed. Now screenshots from particular test method are saved in separate sub folder in a folder named after test class instead of saving screenshots in folders named after steps where errors have been occurring. Screenshot filename now consists of name a step and date and time of error.

###Removed features###
- **TestUnium.Selenium.WebDriving.Paging.NameAttribute** was transferred into part of core module **TestUnium.Annotating.NameAttribute**. Now this attribute may be used not only with **PageObjects** but with **Steps**.

##v. 1.0.6##
###New features###
- **MakeScreenshot** method is now available inside **WebDriverStep** classes.
- New prebuild **StepModule** **TestUnium.Selenium.Stepping.Modules.MakeScreenshotOnFailure** added. This module will do screenshots upon failer in a step. Works regardless whether it is real step or **FakeStep** and with any ExceptionHandlingMode of a step.

###Changes to existing features###
- SeleniumCore test class has default settings customizator changed from **JsonSettingsAttribute** to **AppSettingsAttrubite**.

###Bug fixes###
- Fixed bug with exception during creating of screenshot from _IWebDriver_ by using **IWebDriverDrivenTest.MakeScreenshot** method.

##v. 1.0.3##
###Changes to existing features###
- Small internal refactoring was performed for optimizing internal code structure.
- Declaration of screenshot-related properties were moved from **ISettings** to **IWebSettings**.

###Bug fixes###
- Fixed bug in **WebDriverAttribute** when you might have exception during driver instantiation in settingless test (decorated with **NoSettingsAttribute**). Now if you will try to use _ChromeDriver_ or _InternetExplorerDriver_ in settingless test you will receive proper exception about unavailability of running test due to absence of filepathes to appropriate .exe files.

##v. 1.0.2##

###Changes to existing features###
- License changed from **GNU GPL V3** to **Apache 2.0**
- Usage of Selenium _WebDriver.**Close**_ method inside framework was replaced by _WebDriver.**Quit**_ method since the last one properly disposes WebDriver.

##v. 1.0.1##
###New features###
- This is initial release version of TestUnium.Selenium module which contains logic of working with Selemium WebDriver separated from core assembly. As we plan to use TestUnium in combination with various testing frameworks and scenarios we  need to keep straight and clean modular structure of a framework for better and convenient usage, easy distribution, etc.
- Possibility to set multiple markers to **PageObject** added. Marker resolution mechanism inside PageObjects is improved.
- New _IWebDriver.**GetPage**_ extension method overloads added. New methods allow to pass right another markers to the instance of **PageObject**, suppress IWebElements declared as properties being initialized and markers being checked.

###Changes to existing features###
- Namespace hierarchy was changed for many entities. To fix existing code just fix using directives when needed or remove old one and let ReSharper or any other tool to add new ones automatically.