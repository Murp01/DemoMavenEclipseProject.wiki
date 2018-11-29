When an alert pops up firebug will not be able to recognise the window.  The first thing we need to do is create an alert variable and switch to it.

`Alert alert = driver.switchTo().alert();`


To assert that the text within the alert is correct we need to first get the text using the following line of code

`assertEquals(alert.getText() `

To prevent any issues with the formatting of the text use the following methods after .getText()

`assertEquals(alert.getText().toString().toLowerCase().replaceAll("\\s", ""),`

This takes the string from the alert box and first changes it lower case.  We then remove all spaces from the string by using 2 parameters in replace all.  The first parameter is regex for spaces "\\s", and the second parameters states to replace with no spaces.  All that is left is to add the parameter of what the value from the alert box is being compared against.


`		assertEquals(alert.getText().toString().toLowerCase().replaceAll("\\s", ""), message.toLowerCase().replaceAll("\\s", ""));`

Accept the alert with 

`alert.accept();`


Dead easy that!


	@Then("^the user should be prompted with the following prompt alert \"([^\"]*)\"$")
	public void the_user_should_be_prompted_with_the_following_prompt_alert(String message) throws Throwable {
		Alert alert = driver.switchTo().alert();
		assertEquals(alert.getText().toString().toLowerCase().replaceAll("\\s", ""), message.toLowerCase().replaceAll("\\s", ""));
		//replace followed by reg ex for replace any space with "" - guess this means no spaces?
		alert.accept();	
	}
