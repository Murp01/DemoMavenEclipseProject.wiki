### What's up?

One of my Cucumber steps has an argument that needs to be passed through the step definition method and used in a sendkeys command.  Can you help me CucumberMaster, I'm having great difficulty with this?

```
Scenario: Find people dropdown search
	Given the user is on the homepage
	And clicks on the "Find People" link in the primary navigation
	And Types "Michael" into the name input field
```

### Solution

Oh dear boy, the answer really is quite obvious.  I feel you should go off and figure this out yourself.  However, you have caught me on a giving day.  The difference between this argument and the one used for other methods like a switch case statement is that the method in the POM also uses an argument.

```
	public void TypeInInputName(String name){	
		InputField_Name.click();
		InputField_Name.clear();
		InputField_Name.sendKeys(name);
	}
```

Note that in the above example we need to add the argument and its type within the methods parameters.  As per usual when writing the method within the POM we then have to enter the reference name of the element (from the find statement I hope you have created on in the POM) and use it to access the command.  In the example above we have placed in 3 commands.  The first two may not be necessary but there are times where you are forced to clear the input box.  The third command is our sendkeys command and this is were the argument that is passed from the Cucumber step, to the method's parameter needs to be added.