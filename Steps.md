*An introduction to Steps.*

## What is Step

**Step** - is one of the core concepts of the framework.
It is an abstraction, which is represented by a class, which plays role for the set of actions, wich can be separeted as logically completed one action or step (Login, Logout, SendEmail, CreateUser etc.).

## Anatomy of Step

In order to create a base Step class you need to define a new *public abstract* class, which must be derived from [**WebDriverStep**](https://github.com/takinosaji/TestUnium/blob/develop/src/TestUnium/Instantiation/Stepping/Steps/WebDriverStep.cs) class. In this class you should create a *public* field to initialize custom *Settings*, that will be used in the Step.
See example:
```cs
public abstract class BaseStep : WebDriverStep
    {
        public CustomSettings MySettings => (CustomSettings)Settings;
    }
```
Than you create

## Instantiation of Steps