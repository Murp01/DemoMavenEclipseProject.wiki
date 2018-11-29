When an alert pops up firebug will not be able to recognise the window.  The first thing we need to do is create an alert variable and switch to it.

`Alert alert = driver.switchTo().alert();`


To assert that the text within the alert is correct we need to first get the text 



`		Alert alert = driver.switchTo().alert();`
		`assertEquals(alert.getText()`



	@Then("^the user should be prompted with the following prompt alert \"([^\"]*)\"$")
	public void the_user_should_be_prompted_with_the_following_prompt_alert(String message) throws Throwable {
		Alert alert = driver.switchTo().alert();
		assertEquals(alert.getText().toString().toLowerCase().replaceAll("\\s", ""), message.toLowerCase().replaceAll("\\s", ""));
		//replace followed by reg ex for replace any space with "" - guess this means no spaces?
		alert.accept();	
	}
