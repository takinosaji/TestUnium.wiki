*An introduction to Steps.*

## Table of content

  1. [Introducton of Steps] (https://github.com/takinosaji/TestUnium/wiki/Steps#introduction-of-steps)
  2. [Anatomy of Step] (https://github.com/takinosaji/TestUnium/wiki/Steps#anatomy-of-step)
    - [IExecutableStep(s)] (https://github.com/takinosaji/TestUnium/wiki/Steps#iexecutablesteps)
    - [IStep](https://github.com/takinosaji/TestUnium/wiki/Steps#istep)
    - [Built-in Steps](https://github.com/takinosaji/TestUnium/wiki/Steps#built-in-base-steps)
      - [ExecutableStep](https://github.com/takinosaji/TestUnium/wiki/Steps#executablestep)
      - [KernelDrivenStep](https://github.com/takinosaji/TestUnium/wiki/Steps#kerneldrivenstep)
      - [SettingsDriverStep](https://github.com/takinosaji/TestUnium/wiki/Steps#settingsdriverstep)
      - [WebDriverStep](https://github.com/takinosaji/TestUnium/wiki/Steps#webdriverstep)
  3. [Invocation of Steps] (https://github.com/takinosaji/TestUnium/wiki/Steps#invocation-of-steps)
  4. [Fake Steps] (https://github.com/takinosaji/TestUnium/wiki/Steps#fake-steps)

## Introduction of Steps
**Step** - is one of the core concepts of the framework.
It is an abstraction, which is represented by a class, which plays role for the set of actions, wich can be separeted as logically completed one action or step (Login, Logout, SendEmail, CreateUser etc.).

## Anatomy of Step ##
### IExecutableStep(s) ###
**Step** - is a class, which implements [IExecutableSte\<TReturnType\>](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Stepping/Steps/IExecutableStep.cs) for steps which return some value or [IExecutableStep](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Stepping/Steps/IExecutableStep.cs) for steps which don't return any value.
These interfaces define 
```cs  
    TReturnType Execute();
``` 
and 
```cs  
    void Execute();
``` 
accordingly. These methods are core places to put logic of a step. When you design Step which must return some result use generic version of interface.
 Both of this interfaces are inherited from [IStep](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Stepping/Steps/IStep.cs) interface.

### IStep  ###
[IStep](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Stepping/Steps/IStep.cs) - interface which defines following properties and methods:
 - `IStepExecutor Executor` - stores a reference to an instance of the class or step, from which current step was called.
 - `String CallingMethodName` - is the service property which is used in framework, it shouldn't be used directly.
 - `String Name` - this property which may contain the literal name of the step. In build-in step classes it is set with customizing your step class with *NameAttribute*.
 - `Boolean IsFakeStep` - is the property, which determine whether step is a real step or *Fake* step (when in *Do* method you passed step code in lambda-expression). 
 - `StepState State` - is the property, which contains current step state.
 - `StepExceptionHandlingMode ExceptionHandlingMode` - this property is responsible for the ability of the step to handle he exceptions. By default it has value *re-throw* - doesn't absorb expressions.
 - `Exception LastException` - is the property, which stores en exception, that occurred in the step.
 - `void PreExecute()` - this is the method, which executed before method *Execute()*, and where you should define all service logic to verify the initial data (for ex., to validate step fields data with *Code Contracts*).
 
Seems all properties are defined by interface and are being public, you can access them inside the Step. But you should remember that some of them are service properties and shouldn't being changed.

See example of creation of the Step:
```cs
public class SayHelloStep : IExecutableStep<String>
{
    public string CallingMethodName{get;set;}
    public StepExceptionHandlingMode ExceptionHandlingMode{get;set;}
    public IStepExecutor Executor{get;set;}
    public bool IsFakeStep{get;}
    public Exception LastException{get;set;}
    public string Name{get;}
    public StepState State{get;set;}

    public String Execute() { return "Hello!" }
    public void PreExecute() { /// your code. }
}
```

### Built-in base Steps ###
#### ExecutableStep ####
As you can see from example atop there are a lot of properties which must be implemented in your class. In order to simplify creation of the steps we created `ExecutableStepCore` class, which implement all required properties and virtual pre-execute method as empty method since it is not always used. So you can inherit your class from this base class and implement one of `IExecutableStep` interfaces and implement only `Execute` method with you logic. Looks better? Yep, but not enough. We have created [`ExecutableStep`](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Stepping/Steps/Core/ExecutableStep.cs) and [`ExecutableStep<TResult>`](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Stepping/Steps/Core/ExecutableStep.cs) classes.
So, you step initially may look like:
```cs
public class SayHelloStep : ExecutableStep<String>
{
    public String Execute() { return "Hello!" }
}
```

#### KernelDrivenStep ####
   Since the framework is closely linked with the concept of *Dependency Inversion(DI)* we encourage and provide opportunity to use this concept. We use *Ninject Framework* for DI. Through the DI we create many objects: PageObjects, Steps and others. To use DI we provide an access to *Inversion of Control(IoC)* container with property *IKernel*. If you will inherit this class, than the link to current property of *Ninject Kernel* will be placed in this property, and it will refer to the current executed class.

 
#### SettingsDriverStep ####
[SettingsDriverStep](https://github.com/takinosaji/TestUnium/blob/b5af3365501d8bb9f8075e6986871a448cae987d/src/TestUnium/Stepping/Steps/Settings/SettingsDrivenStep.cs) is inherited from [KernelDrivenStep](https://github.com/takinosaji/TestUnium/blob/b5af3365501d8bb9f8075e6986871a448cae987d/src/TestUnium/Stepping/Steps/Kernel/KernelDrivenStep.cs) and it extends your class with a property `ISettings Settings`, which holds a reference to an object representing [Setting](https://github.com/takinosaji/TestUnium/wiki/Settings) of your current test context.

#### WebDriverStep ####
[WebDriverStep](https://github.com/takinosaji/TestUnium/blob/b5af3365501d8bb9f8075e6986871a448cae987d/src/TestUnium.Selenium/Stepping/WebDriverStep.cs) is inherited from [WebDriverDrivenStepCore](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium.Selenium/Stepping/WebDriverDrivenStepCore.cs), which provides you with property `IWebDriver Driver` and additional methods: `MakeScreenshot()`, `GetCallingMethodName()`, and `GetTestClassType()`.  


To simplify the work with steps it is convenient to create an abstract base Step class(derived from [**WebDriverStep**](https://github.com/takinosaji/TestUnium/blob/b5af3365501d8bb9f8075e6986871a448cae987d/src/TestUnium.Selenium/Stepping/WebDriverStep.cs) class), in which initialize custom [Settings](https://github.com/takinosaji/TestUnium/wiki/Settings), that will be used in the Steps.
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

## Invocation of Steps 
In fact steps are special implementations of Strategy design pattern which are invoked by numerous overloads of 'Do<>()' method of your test class or pre-built step types in framework.



To create an instance of the Step in your *Test method* you should pass your step class in the method 'Do<>()'.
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

## Fake Steps 
If you have some code which is not reusable, but you want to separate it from other code inside test method and you want to have all framework features being applied to this code (for example, Step Modules), you can put your code into 'Do<>()' method directly as *lambda-expression*.
See example: 
```cs
  Do(() =>
                {
                    /// your code.
                });
```