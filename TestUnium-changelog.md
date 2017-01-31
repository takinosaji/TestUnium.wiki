##v. 1.1.13##
###Changes to existing features###
- TestUnium is moving from **Ninject** to **Castle Windsor** in regards to **IoC** framework of choice. Thus several public classes related to dependency injection inside framework changed their names. Since that parts are not well documented yet list of changed code entities wont be stated here.
- _UnregisterStepModule_ and _UnregisterStepModules_ methods were temporarily removed from _TestUnium.Stepping.Pipeline.IStepModuleRegistrator_ interface in regards to moving to **Castle Windsor**.

##v. 1.1.12##
###New features###
- Now NuGet package with module is available for wide range of target frameworks: **.Net 4.5 / 4.5.1 / 4.5.2 / 4.6 / 4.6.1**
- **TestUnium.Stepping.Pipeline.UseStepModulesRegistrationStrategyAttribute** was added. This customizer may be used for enriching step execution flow with your own logic of registration of StepModules. This logic should be put in class implementing **TestUnium.Stepping.Pipeline.IStepModuleRegistrationStrategy**. 
- **TestUnium.Stepping.UseWithStepModuleAttribute** was added. It customizes Step classes and allows to predefine StepModules which will be invoked in non reusable manner for particular step regardless of whether they were registered globally or not.
- **TestUnium.Core.ConfigureKernelAttribute** was added. It customizes test classes and allows to inject your own instance of _IKernel_ based type which will be used in dependency injection and resolving operations related to target test class. For accomplishing this just create class which implements **TestUnium.Core.Configuration.IKernelConfigurer** with instantiation of required kernel and pass it's type to attribute constructor.

###Changes to existing features###
- **TestUnium.Settings.ISettings** interface was extended with `ISettingsContext Context` property. It means that now instance of your settings class will hold a reference to test class which it belongs to. That may be useful for manipulationg with public members of your test class in `PostInitialize` method of your settings class.
- **TestUnium.Sessioning.ISession** interface was extended with:
 1. **ISession Configure(Action<ISessionContext> contextSetUpAction)** - which makes possible configure session context without writing plugins.
 2. **ISession ConfigureKernel(Action<IKernel> kernelSetUpAction)**  - which makes possible configure session kernel context without writing plugins.

##v. 1.1.10##
###New features###
- **TestUnium.Annotating.NameAttribute** was added. It can be used for giving string based name to framework parts such as **Steps**.
- Opportunity to restrict appliance of StepModules to Steps with new customizators for was added:
  - **TestUnium.Stepping.Pipeline.Conditions.ExcludedStepAttribute** - allows you to define Steps upon which step module will not be invoked. Multiple customizators allowed. Inherited. Accepts more than one step.
  - **TestUnium.Stepping.Pipeline.Conditions.TargetStepAttribute** - allows you to define Steps upon which step module will be invoked and ignored for others. Multiple customizators allowed. Inherited. Accepts more than one step.
  - **TestUnium.Stepping.Pipeline.Conditions.StepConditionsAttribute** - allows you to define conditions which must be satisfied in step for invocation of particular StepModule.  Multiple customizators allowed. Inherited.
  - **TestUnium.Stepping.Pipeline.Conditions.RealStepOnlyAttribute** - restricts appliance of StepModule for real step classes only.
  - **TestUnium.Stepping.Pipeline.Conditions.FakeStepOnlyAttribute**- restricts appliance of StepModule for fake step classes only.

###Changes to existing features###
- Target version of _.NET_ framework was changed to v. 4.5.
- **IStep** interface was extended by **String Name** property. If Step was decorated with **NameAttribute** this property will return value passed into customizator otherwise - name of a class. Mostly used by framework itself but can be useful for potentially for user.
- Signatures of **Do** methods were changed. Parameter _**callingMethodName**_ with default value was added. This parameter should never be used by calling code and is required for internal framework needs.

##v. 1.1.8##
###New features###
- New settings customizator **UseAppSettingsAttribute** was added. It fills **public non-static properties** of settings object of your test class with values from `AppSettings` section of default _.NET_ configuration file. Your **appsetting** should be named according following pattern to be recognized and set by framework: `<add key="{YourSettingsClassName}.{PropertyToBeSetName}" value="{YourValue}"/>`. Keys are **case sensitive** to their property-based parties. Also keep in mind that if you want to set value of non-string property from settings file type of that property must have `{SomeType} Parse(String value)` method for conversion.

###Changes to existing features###
- **IStep** interface was extended by **IStepExecutor Executor** property. It will be actively used by framework itself but you can also use it for retrieving of an instance of test class or step class which have invoked current step.
- **SettingsAttribute** customizator renamed to **UseJsonSettingsAttribute**.
- **ISettings.PostDeserializeAction** was renamed to **ISettings.PostInitializationAction**
- **ICustomizer<TType>** interface was extended by **void PostExecute()** method. This method is initially implemented in **CustomizationAttribute** class as empty virtual method. It means that you are not obliged to override it if there is no need in it. It may be used to do additional work after main Customize method. It is being invoked by processing pipeline right after last one. Useful for Customizers which allows inheritance to implement some obligatory logic in it which would be lost if contained in overriden Customize method.

##v. 1.1.5##
###New features###
 - New helpful **Step**-classes containing different injectable components were added:
   - **SettingsDrivenStep** which inherits from **KernelDrivenStep** and contains ISettings property with current settings instance injected.
   - **KernelDrivenStep** which contains _Ninject IKernel_ property with current working IKernel for a current test class instance injected.
 - IStep interface and its implementations were extended with virtual empty method `void PreExecute()` which may be overridden and used for containing any service logic being invoked before **Execute** method. Typical usage of this method to contain step validation logic and any conditions which must me ensured for planned execution of step. Since steps are resolved via IoC container and data is passed via delegates in **Do** method it is very easy to forget supply step with required data while using it. That is why architect of a step must have a place for validation of step class members.
 - [RequiredAttribute](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.requiredattribute(v=vs.110).aspx) support for **Step**-classes fields and properties added. Now in order to ensure that before invocation of **Execute** method of a step his necessary fields and properties were set just decorate them with this well-known .Net attribute. But

###Changes to existing features###
- Small internal refactoring was performed for optimizing internal code structure.

##v. 1.1.4##
##Changes to existing features##
- License changed from **GNU GPL V3** to **Apache 2.0**

##v. 1.1.3##
###New features###
- Possibility to intercept and consume exceptions raised inside of steps (their Execute methods) has been added. **IStep** interface was extended with _ExceptionHandlingMode_ property of **StepExceptionHandlingMode** type. Initially all exceptions will be re-thrown and _ExceptionHandlingMode_ property is set to **Rethrow**. You can change this property during invocation of **Do** method by passing _exceptionHandlingMode_ parameter or you can set this property manually in step customization delegate passed into **Do** method or in any place You want. inside step _Execute_ method.

###Changes to existing features###
- Signatures of **Do** methods were extended. Now they receive additional optional parameter _exceptionHandlingMode_.

##v. 1.1.1##
###Changes to existing features###
- This is first release version of TestUnium as module without logic related to **_Selemium WebDriver_**. As we plan to use TestUnium in combination with various testing frameworks and scenarios we need to keep straight and clean modular structure of a framework for better and convenient usage, easy distribution, etc.
- **StepExecutionResult** enum was removed. Instead of using it use **StepState** enum.


##v. 1.0.0##
###New features###
- New  **GetPage** extension method reloads added. They allow now overwrite predefined markers and suppress marker validation for a particular PageObject.

###Changes to existing features###
- **MarkerAttribute** become allowed for multiple application. Thus you may specify as many markers for PageObject as you wish.
