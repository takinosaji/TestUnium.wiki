*An introduction to Steps.*

## Table of content

  1. [Introducton of Steps] (https://github.com/takinosaji/TestUnium/wiki/Steps#introduction-of-steps)
  2. [Anatomy of Step] (https://github.com/takinosaji/TestUnium/wiki/Steps#anatomy-of-step)
    - [IExecutableStep(s)] (https://github.com/takinosaji/TestUnium/wiki/Steps#iexecutablesteps)
    - [IStep](https://github.com/takinosaji/TestUnium/wiki/Steps#istep)
    - [Pre-built Steps](https://github.com/takinosaji/TestUnium/wiki/Steps#prebuilt-steps)
  3. [Invocation of Steps] (https://github.com/takinosaji/TestUnium/wiki/Steps#invocation-of-steps)
  4. [Fake Steps] (https://github.com/takinosaji/TestUnium/wiki/Steps#fake-steps)

## What is Step

**Step** - is one of the core concepts of the framework.
It is an abstraction, which is represented by a class, which plays role for the set of actions, wich can be separeted as logically completed one action or step (Login, Logout, SendEmail, CreateUser etc.).

## Anatomy of Step ##
### IExecutableStep(s) ###
**Step** - is a class, which implements [IExecutableStep<TReturnType>](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Stepping/Steps/IExecutableStep.cs) for steps which return some value or [IExecutableStep](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Stepping/Steps/IExecutableStep.cs) for steps which don't return any value.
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
[IStep](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Stepping/Steps/IStep.cs) interface contains next properties and methods:
 - `IStepExecutor Executor` - stores a reference to an instance of the class or step, from which current step was called.
 - `String CallingMethodName` - is the service property which is used in framework, it shouldn't be used directly.
 - `String Name` - this property contains the name of the step, which can be set with *Name* attribute.
 - `Boolean IsFakeStep` - is the property, which determine whether step is a real step or *Fake* step (when in *Do()* method you passed step code in lambda-expression). 
 - `StepState State` - is the property, which contains current step state.
 - `StepExceptionHandlingMode ExceptionHandlingMode` - this property is responsible for the ability of the step to handle he exceptions. By default it has value *re-throw* - doesn't absorb expressions.
 - `Exception LastException` - is the property, which stores en exception, that occurred in the step.
 - `void PreExecute()` - this is the method, which executed before method *Execute()*, and where you should define all service logic to verify the initial data (for ex., to validate step fields data with *Code Contracts*).
 
Seems all properties are defined by interface and are being public, you can access them inside the Step. But you should remember that some of them are service properties and shouldn't being changed.


See example of the Step:
```cs
 public class MyStep : IExecutableStep<Int32>
    {
        public string CallingMethodName
        {
            get
            {
                throw new NotImplementedException();
            }

            set
            {
                throw new NotImplementedException();
            }
        }

        public StepExceptionHandlingMode ExceptionHandlingMode
        {
            get
            {
                throw new NotImplementedException();
            }

            set
            {
                throw new NotImplementedException();
            }
        }

        public IStepExecutor Executor
        {
            get
            {
                throw new NotImplementedException();
            }

            set
            {
                throw new NotImplementedException();
            }
        }

        public bool IsFakeStep
        {
            get
            {
                throw new NotImplementedException();
            }
        }

        public Exception LastException
        {
            get
            {
                throw new NotImplementedException();
            }

            set
            {
                throw new NotImplementedException();
            }
        }

        public string Name
        {
            get
            {
                throw new NotImplementedException();
            }
        }

        public StepState State
        {
            get
            {
                throw new NotImplementedException();
            }

            set
            {
                throw new NotImplementedException();
            }
        }

        public int Execute()
        {
            throw new NotImplementedException();
        }

        public void PreExecute()
        {
            throw new NotImplementedException();
        }
    }
```
As you can see there are a lot of properties to be defined in the step. In order to simplify creation of the step there are several base classes, which determine all needed properties and methods, including pre-execute method.


In the example above we derived also from abstract class [WebDriverDrivenStepCore](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium.Selenium/Stepping/WebDriverDrivenStepCore.cs), which provides you with *WebDriver* instance, additional methods: *MakeScreenshot*, *GetCallingMethodName*, *GetTestClassType* and *Settings*.  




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

## Invocation of Steps 
In fact steps are special implementations of Strategy design pattern which are invoked by numerous overloads of `Do` method of your test class or pre-built step types in framework.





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