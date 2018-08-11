## What's up?

One of my Cucumber steps has an argument that needs to be passed through the step definition method and used in a sendkeys command.  Can you help me CucumberMaster, I'm having great difficulty with this?

```
Scenario: Find people dropdown search
	Given the user is on the homepage
	And clicks on the "Find People" link in the primary navigation
	And Types "Michael" into the name input field
```

## Solution

Oh dear boy, the answer really is quite obvious.  I feel you should go off and figure this out yourself.  However, you have caught me on a giving day.  

### Step Definition page

First we need to create the method within the Step Definition file for the step.  We can either manually write out the method or run the Cucumber feature file to have a template created for us.  It should look something like:

```
@Given("^Types \"([^\"]*)\" into the name input field$")
public void types_into_the_name_input_field(String arg1) throws Throwable {
    // Write code here that turns the phrase above into concrete actions
    throw new PendingException();
}
```

We then need to delete the comment and the "throw new PendingException();".  Although not necessary we will change the name of the argument within the method's parameter to something relevant to what we are using as the argument.  For this example we will change it to "name".

```
public void types_into_the_name_input_field(String names) throws Throwable {
```  

Then the Page Object Model needs to be instantiated within the method so we can call its objects or methods.

```
	@Given("^Types \"([^\"]*)\" into the name input field$")
	public void types_into_the_name_input_field(String names) throws Throwable {
		FindLawyerPOM findLawyer = new FindLawyerPOM(driver);
```

Finally for the step definition file we need to create the command that will send the keys to the input field.  Seeing as we are using a page object model to store all of a webelement objects, we need to open the Webpage's POM.

### POM

The difference between this argument and the one used for other methods like a switch case statement is that the method in the POM also uses an argument.

```
	public void TypeInInputName(String name){	
		InputField_Name.click();
		InputField_Name.clear();
		InputField_Name.sendKeys(name);
	}
```

Note that in the above example we need to add the argument and its type within the methods parameters.  As per usual when writing the method within the POM we then have to enter the reference name of the element (from the find statement I hope you have created on in the POM) and use it to access the command.  In the example above we have placed in 3 commands.  The first two may not be necessary but there are times where you are forced to clear the input box.  The third command is our sendkeys command and this is were the argument that is passed from the Cucumber step, to the method's parameter needs to be added.

Now we move back to the webpage's Step Definition file. 

Step Definition page

We have already instantiated the FindLawyer page object within the method 

```
FindLawyerPOM findLawyer = new FindLawyerPOM(driver);
```

and called it "findLawyer" 

This allows us to call the object and all of its methods within the method.  All we need to do is type "findLawyer" and then type "." to display all of the page objects methods.  So within the SD method type "findLawyer." and select the "TypeInInputName();" from the POM method drop down.  Then we add the argument into the parameters.

```
findLawyer.TypeInInputName(names);
```

The SD method should now appear as below.

```
	@Given("^Types \"([^\"]*)\" into the name input field$")
	public void types_into_the_name_input_field(String names) throws Throwable {
		FindLawyerPOM findLawyer = new FindLawyerPOM(driver);
		findLawyer.TypeInInputName(names);	
	}
```  

Now run the test from the test runner or Cucumber file and cross your fingers.  If it doesn't work you've done something wrong.  If it does work, a small nod of acknowledgment is your reward from the CucumberMaster.