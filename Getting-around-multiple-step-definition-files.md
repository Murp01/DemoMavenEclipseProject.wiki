## Summary

## Problem

The problem that has been bugging me for a while on different Cucumber frameworks I have attempted is using multiple step definition files.  This is necessary for large frameworks to separate the SD files into categories rather than using one humongous SD file for all the step definitions.

Most online tutorials point towards using a Dependency Injection module to implement this (or outright don't cover multiple SDs).  For one reason or other I just can't get this to work. 

## What is the cause of the problem with multiple SDs?

The problem as I understand it is that when a test is being executed, an instance of a driver is created.  This driver instance state will change as it moves through each step definition method.  If using multiple step definition files the driver state will be reset when moving from one SD file to another so once it is implemented within the next SD file, it will have completely reset and will not carry out any actions

## What was the solution?

The solution was to create an abstract step definition file that contained a method called getDriver that would be inherited by each SD page.

'''java
public class AbstractPageStepDefinition {
	protected static WebDriver driver;
	
	protected WebDriver getDriver(){
		if (driver == null){
			driver = new FirefoxDriver();
		}
		return driver;
	}
'''
I then removed the private static WebDriver line from each Step Def file and replaced them with

	WebDriver driver = getDriver();

Which calls the getDriver method from the abstract class.


