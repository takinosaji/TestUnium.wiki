*An introduction to Steps Modules.*

## Table of content

  1. [Introducton of Steps Modules](https://github.com/takinosaji/TestUnium/wiki/Steps-Modules#introduction-of-steps-modules)
  2. [Anatomy of Steps Modules](https://github.com/takinosaji/TestUnium/wiki/Steps-Modules#anatomy-of-step-module)
  3. [Invocation of Steps Modules](https://github.com/takinosaji/TestUnium/wiki/Steps-Modules#invocation-of-step-module)

## Introduction of Steps Modules
**Step Module** - it is an abstraction, which is represented by a class, which plays role for the set of actions, that are applied before and/or after of invocation of different steps. Here, for example, you can analyze step result and do some action based on successful step completed or not.

## Anatomy of Step Module ##

**Step Module ** - is a class, which implements [IStepModule](https://github.com/takinosaji/TestUnium/blob/master/src/TestUnium/Stepping/Modules/IStepModule.cs). This interface defines 
```cs  
     void AfterExecution(IStep step, StepState state);
``` 
and 
```cs  
    void BeforeExecution(IStep step);
```
methods, which are core places to put logic of a step module. 

See example of creation of the Step Module:
```cs
public class YourStepModule: IStepModule
{
    public void BeforeExecution(IStep step) { /// your code. }
    public void AfterExecution(IStep step, StepState state){ /// your code. }
}
```
Step Module may have conditions, set by attributes, which restrict appliance of Step Module to your step. For example, if you want Step Module to be applied to only exact step, you may use the attribute *TargetStep*:
```cs
[TargetStep(typeof(StepOnWhichStepModuleToBeAppliedFor))]
```


## Invocation of Step Module 
To make Step Module work you have to register it  in the constructor of your test class.
See example:

```cs
RegisterStepModule<YourStepModule>();
```
You can register as many Step Modules as you want. To cancel the registration you should use:
```cs
UnregisterStepModule<YourStepModule>();
```