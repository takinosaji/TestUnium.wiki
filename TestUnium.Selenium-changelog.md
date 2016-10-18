##v. 1.0.3##
 
###Changes to existing features###
- Small internal refactoring was performed for optimizing internal code structure.
- Declaration of screenshot-related properties were moved from **ISettings** to **IWebSettings**.

###Bug fixes###
- Fixed bug in **WebDriverAttribute** when you might have exception during driver instantiation in settingless test (decorated with **NoSettingsAttribute**). Now if you will try to use _ChromeDriver_ or _InternetExplorerDriver_ in settingless test you will receive proper exception about unavailability of running test due to absence of filepathes to appropriate .exe files.

## v. 1.0.2##

##Changes to existing features##
- License changed from **GNU GPL V3** to **Apache 2.0**
- Usage of Selenium _WebDriver.Close_ method inside framework was replaced by _WebDriver.Quit_ method since the last one properly disposes WebDriver.