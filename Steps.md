*An introduction to Steps.*

## Table of content

  1. [What is Step] (https://github.com/takinosaji/TestUnium/wiki/PageObjects#what-is-pageobject)
  2. [Anatomy of Step] (https://github.com/takinosaji/TestUnium/wiki/PageObjects#anatomy-of-pageobject)
     * [Markers](https://github.com/takinosaji/TestUnium/wiki/MarkerAttribute)
     * [Names](https://github.com/takinosaji/TestUnium/wiki/NameAttribute)
     * [Lazy loading](https://github.com/takinosaji/TestUnium/wiki/LazyAttribute)
  3. [Instantiation of Steps] (https://github.com/takinosaji/TestUnium/wiki/PageObjects#instantiation-of-pageobjects)

## What is Step

**Step** - is one of the core concepts of the framework.
It is an abstraction, which is represented by a class, which plays role for the set of actions, wich can be separeted as logically completed one action or step (Login, Logout, SendEmail, CreateUser etc.).

## Anatomy of Step
To simplify the work with steps it is convenient to create an abstract base Step class(derived from [**WebDriverStep**](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Instantiation/Stepping/Steps/WebDriverStep.cs) class), in which initialize custom [Settings](https://github.com/takinosaji/TestUnium/wiki/Settings), that will be used in the Steps.
See example:
```cs
public abstract class BaseStep : WebDriverStep
    {
        public CustomSettings MySettings => (CustomSettings)Settings;
    }
```
Than you create Steps classes derived from base Step class, where you override method *Execute* and provide appropriate logic in it.
See example of Login step:

```cs
public class Login : BaseStep 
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

If you want to pass some data in the step you can use *lambda expressions*. In order to reuse step ('CreateUser' in example) with different data you should create fields for that needed data ('userName' and 'password' in example):

```cs
public class CreateUser: BaseStep 
    {
         String userName = UserName;
         String password = Password;

         public override void Execute()
        {   
            var adminPage = Driver.GetPage<AdminPage >();
            adminPage.UserNameField.SendKeys(userName);
            adminPage.UserPasswordField.SendKeys(password);
        }
    }
```
In this case you provide lambda expressions while instantiate the step with needed data:
```cs
public void SomeTestMethod()
        {
            Do<CreateUser>(s => { 
                   s.UserName= "user1";
                   s.Password= "password1";
            });
        }
```

There is also a possibility to create a Step, which will return some data. In this case you should derive your Step class from *WebDriverStep\<T\>*, where *\<T\>* - object type you want to return from step execution. Of course, don't forget to initialize custom *Settings*.

See example, where you want step to return user ID after user is created:
```cs
public class CreateUser: WebDriverStep<int>
    {
         public CustomSettings MySettings => (CustomSettings)Settings; 

         public override void int Execute()
        {   
            var adminPage = Driver.GetPage<AdminPage >();
            adminPage.UserNameField.SendKeys(MySettings.UserName);
            adminPage.UserPasswordField.SendKeys(MySettings.Password);

            return adminPage.GetUserId; 
        }
    }
```

## Instantiation of Steps 

To create an instance of the Step in your *Test method* you should pass your step class in the method *Do<>()*.
See example:

```cs
public void TestMethod()
        {
            Do<Login>();
        }
```

To create an instance of the Step, which return data, you should pass the type of returning object in the method *Do* and save returning data in the variable, see example:

```cs
public void TestMethodWithReturningDataFromTheStep()
        {
            var newUserID = Do<CreateUser, int>();
        }
```