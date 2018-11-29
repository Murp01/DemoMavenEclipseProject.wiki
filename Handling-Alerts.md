


`	@Then("^the user should be prompted with the following prompt alert \"([^\"]*)\"$")`
	`public void the_user_should_be_prompted_with_the_following_prompt_alert(String message) throws Throwable {`
		`Alert alert = driver.switchTo().alert();`
		`assertEquals(alert.getText().toString().toLowerCase().replaceAll("\\s", ""), message.toLowerCase().replaceAll("\\s", ""));`
		`//replace followed by reg ex for replace any space with "" - guess this means no spaces?`
		`alert.accept();	`
	`}`
