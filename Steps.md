*An introduction to Steps.*

## What is Step

**Step** - is one of the core concepts of the framework.
It is an abstraction, which is represented by a class, which plays role for the set of actions, wich can be separeted as logically completed one action or step (Login, Logout, SendEmail, CreateUser etc.).

## Anatomy of Step

Firstly you should define a *public abstract* base Step class, which must be derived from [**WebDriverStep**](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Instantiation/Stepping/Steps/WebDriverStep.cs) class. In this class you should create a *public* field to initialize custom *Settings*, that will be used in the Step.
See example:
```cs
public abstract class BaseStep : WebDriverStep
    {
        public CustomSettings MySettings => (CustomSettings)Settings;
    }
```
Than you create Steps classes derived from base Step class, where you override metod *Execute* and provide appropriate logic in it.
See example:
```cs
public abstract class Login : BaseStep 
    {
         public override void Execute()
        {
            Driver.Navigate().GoToUrl(MySettings.MainUrl);
            var mainPage = Driver.GetPage<MainPage>();
            mainPage.LoginNameField.SendKeys(MySettings.LoginName);
            mainPage.PasswordField.SendKeys(MySettings.Password);
            mainPage.SignInButton.Click(); 
        }
    }
```

## Instantiation of Steps