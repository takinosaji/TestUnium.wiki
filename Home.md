*An introduction to TestUnium.*

Welcome to the TestUnium wiki!

## Table of content
  1. [What is TestUnium?]
  2. [TestUnium is not a test runner...yet:)] ()  
  3. 

### What is TestUnium?
**TestUnium** was originally born from [java library](https://github.com/takinosaji/jUnium) for help in writing UI tests for [my wife :)](https://github.com/redheadTriss) it has grown to standalone framework for .NET with all advantages of the technology.
TestUnium is a toolset, which is built using Design Patterns, [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection), with elements of [Aspect Oriented Programming](https://en.wikipedia.org/wiki/Aspect-oriented_programming), which helps to keep your code clean structured, helps to be compliant with SOLID principles.
It is modular framework designed for writing accurate, scalable code in tests. So far it consists from several modules:
 - **TestUnium** - core module which contains an "engine" of the framework: basic abstractions and implementations used in other modules.
 - **TestUnium.Selenium** - framework module integrated with [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver) for developing UI tests. 

### TestUnium is not a test runner...yet:)

In fact TestUnium is a bridge between test runner frameworks and other tools which are required for developing of various type of tests. It is not a test runner yet with all following consequences:
 - TestUnium cannot run your tests, you still need choose existing one and follow it's rules.
 - TestUnium doesn't affect test flow and as useful symbiotic works atop of ones.
 - TestUnium offers instruments but doesn't oblige you to use all or any of them. In each particular situation you may choose different functionality for successful resolving of your task.


