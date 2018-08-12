## What are arrays and how are they useful?

## Create a list of same type webelements and iterate through them to identify visible elements

### Problem

CucumberMaster, I have a test whereby a search term is entered into a website's input box and the results are filtered to the side.  I am struggling to find a way to identify only the visible elements on the page.  When I try to search elements my test will locate both hidden and visible elements.  If you can help me you would mend my broken spirit.

### Solution

Pleb, your prayers have been answered as I have decided to help you solve this ridiculously easy conundrum.  The first thing we need to do is create a list that captures all the webelements both hidden and visible:
```
List<WebElement> returnProfile = driver.findElements(By.cssSelector("span[class='listCta__subtitle listCta__subtitle--top ellipsis']"));
```	
The code above creates a list called 'returnProfile' this uses findelements to locate the cssselector elements.  Each element it picks up with the class name entered in the parameters will be stored in the "returnProfile" list.
We then create an if statement that will check if the list size is more than 0 (otherwise we will some code in an else statement eventually to deal with an empty list).  
```
		List<WebElement> returnProfile = driver.findElements(By.cssSelector("span[class='listCta__subtitle listCta__subtitle--top ellipsis']"));	
		if(returnProfile.size() >0){
}
```

If this condition is met we will then use a "for loop" to tell the executor how many webelements there are so it knows how many times to iterate through them.
```
	public void asserts_all_returned_profiles_names_contain_the_word(String arg1) throws Throwable {
		//also need to check if there is a load more button
		List<WebElement> returnProfile = driver.findElements(By.cssSelector("span[class='listCta__subtitle listCta__subtitle--top ellipsis']"));	
		if(returnProfile.size() >0){
			for (int i = 0; i <returnProfile.size(); i++){			

			}
		}
	}
```
At this point the code will iterate through all webelements that the cssLocator finds(hidden and visible).  For the test we are running we only need to acknowledge visible elements.  To do this we need to add the below if statement code within the for loop:
```
				if(returnProfile.get(i).isDisplayed()==true){
					System.out.println("Is enabled");
				}
```
This if statement will use the integer value from the 'i' iteration counter (from the for loop) to locate that iteration's value from the "returnProfile" list and check if it is displayed.  If it is displayed the code within the if statement will be executed.

### Completed code

```
	@Given("^asserts all returned profiles names contain the word \"([^\"]*)\"$")
	public void asserts_all_returned_profiles_names_contain_the_word(String arg1) throws Throwable {
		//also need to check if there is a load more button
		List<WebElement> returnProfile = driver.findElements(By.cssSelector("span[class='listCta__subtitle listCta__subtitle--top ellipsis']"));	
		if(returnProfile.size() >0){
			for (int i = 0; i <returnProfile.size(); i++){			
				if(returnProfile.get(i).isDisplayed()==true){
					System.out.println("Is enabled");
				}
			}
		}
	}
```

## One step further (asserting that each webelement contains a string from the method's argument)

```
	@Given("^asserts all returned profiles names contain the word \"([^\"]*)\"$")
	public void asserts_all_returned_profiles_names_contain_the_word(String arg1) throws Throwable {
		
		List<WebElement> returnProfile = driver.findElements(By.cssSelector("span[class='listCta__subtitle listCta__subtitle--top ellipsis']"));
		if(returnProfile.size() >0){
			for (int i = 0; i <returnProfile.size(); i++){			
				if(returnProfile.get(i).isDisplayed()==true){	
					System.out.println(returnProfile.get(i).getText());
					Assert.assertTrue(returnProfile.get(i).getText().contains(arg1));	
				}
			}
		}
		else{
			System.out.println("There are no names that match the search term " + arg1 + ".");
		}
	}
```
