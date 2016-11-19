*An introduction to Settings.*
## Table of content

  1. [What is Settings] (https://github.com/takinosaji/TestUnium/wiki/Settings#what-is-settings)
  2. [Anatomy of Settings] (https://github.com/takinosaji/TestUnium/wiki/Settings#anatomy-of-settings)
  3. [Instantiation of Settings] (https://github.com/takinosaji/TestUnium/wiki/Settings#instantiation-of-settings)

## What is Settings
We provide an opportunity to load Settings in any custom format from Settings file: *.app* settings or *.json* file.
We have default class [`SettingsBase`](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Settings/SettingsBase.cs). To create your settings you derived from this class and use appropriate Customizator with passing type of Object, representing your Settings, into Customizing constructor. 


**Settings** - it is the customization class of the testing project, which consists of the custom static data that can be used in the tests, Steps and PageObjects.

## Anatomy of Settings
In order to create Settings you need to define a new class, which must be derived from [`IWebSettings`](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium.Selenium/Settings/IWebSettings.cs) interface. This interface already has basic properties, but you can add another properties in your class as many as you need.

Have a look at the example of simple **Settings class**:
```cs
public class CustomSettings: IWebSettings
    {
        public void PostDeserializationAction()
        {           
            MainUrl = "http://main.url";       
            AnotherUrl = "http://another.url.for.tests";
            ChromeDriverPath = "C:/PathToChromeDriver";
            IeDriverPath = "C:/PathToIEDriver";          
        }

        public string MainUrl { get; set; }
        public bool MakeScreenshotOnError { get; set; }
        public string ScreenshotSystemPath { get; set; }
        public string ScreenshotUrlPath { get; set; }
        public int ScreenshotFolderCapacity { get; set; }
        public string LogSystemPath { get; set; }
        public string LogUrlPath { get; set; }
        public int LogFolderCapacity { get; set; }
        public string WebAppUrl { get; set; }
        public string ChromeDriverPath { get; set; }
        public string IeDriverPath { get; set; }

        public string AnotherUrl { get; set; } //this property added by me     
    }
```
In `PostDeserializationAction()` method we override those fields, that has been set in any custom format from Settings file: *.app* settings or *.json* file.

## Instantiation of Settings

In order to initialize custom Settings, that will be used in the tests you should declare an attribute before every Test Class or before your BaseTest class:

```cs
  [Settings(typeof(YourSettings))]
    public abstract class BaseTest : SeleniumCore, IDisposable
    {
        public YourSettings MySettings => (YourSettings)Settings;

        protected BaseTest()
        {
            ApplyCustomization();
        }
        public void Dispose()
        {
            ShutDownWebDriver();
        }
    }
```

