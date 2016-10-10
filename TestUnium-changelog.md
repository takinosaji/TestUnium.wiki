##v. 1.1.1##
###Changes to existing features###
- This is first release version of TestUnium as module without logic related to **_Selemium WebDriver_**. As we plan to use TestUnium in combination with various testing frameworks and scenarios we need to keep straight and clean modular structure of a framework for better and convenient usage, easy distribution, etc.
- **StepExecutionResult** enum was removed. Instead of using it use **StepState** enum.


##v. 1.0.0##
###New features###
- New  **GetPage** extension method reloads added. They allow now overwrite predefined markers and suppress marker validation for a particular PageObject.

###Changes to existing features###
- **MarkerAttribute** become allowed for multiple application. Thus you may specify as many markers for PageObject as you wish.
