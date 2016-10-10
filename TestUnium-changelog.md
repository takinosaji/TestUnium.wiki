##v. 1.1.5##
###New features###
 - New helpful **Step**-classes containing different injectable components were added:
   - **SettingsDrivenStep** which inherits from **KernelDrivenStep** and contains ISettings property with current settings instance injected.
   - **KernelDrivenStep** which contains _Ninject IKernel_ property with current working IKernel for a current test class instance injected.

###Changes to existing features###
- Small internal refactoring was performed for optimizing internal code structure.

##v. 1.1.4##
##Changes to existing features##
- License changed from **GNU GPL V3** to **Apache 2.0**

##v. 1.1.3##
###New features###
- Possibility to intercept and consume exceptions raised inside of steps (their Execute methods) has been added. **IStep** interface was extended with _ExceptionHandlingMode_ property of **StepExceptionHandlingMode** type. Initially all exceptions will be re-thrown and _ExceptionHandlingMode_ property is set to **Rethrow**. You can change this property during invocation of **Do** method by passing _exceptionHandlingMode_ parameter or you can set this property manually in step customization delegate passed into **Do** method or in any place You want. inside step _Execute_ method.

###Changes to existing features###
- Signatures of **Do** methods were extended. Now they receive additional unnecessary parameter _exceptionHandlingMode_.
- Usage of Selenium _WebDriver.**Close**_ method inside framework was replaced by _WebDriver.**Quit**_ method since the last one properly disposes WebDriver.

##v. 1.1.1##
###Changes to existing features###
- This is first release version of TestUnium as module without logic related to **_Selemium WebDriver_**. As we plan to use TestUnium in combination with various testing frameworks and scenarios we need to keep straight and clean modular structure of a framework for better and convenient usage, easy distribution, etc.
- **StepExecutionResult** enum was removed. Instead of using it use **StepState** enum.


##v. 1.0.0##
###New features###
- New  **GetPage** extension method reloads added. They allow now overwrite predefined markers and suppress marker validation for a particular PageObject.

###Changes to existing features###
- **MarkerAttribute** become allowed for multiple application. Thus you may specify as many markers for PageObject as you wish.
