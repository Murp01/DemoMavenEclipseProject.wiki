Using an If Statement that compares a variable passed from a parameter to a string value

```
	@When("^selecting \"([^\"]*)\" from the Sort By drop down selector$")
	public void selecting_from_the_Sort_By_drop_down_selector(String selection) throws Throwable {
		careersMeetUs = new CareersMeetUs(driver);	
		if (selection.equals("Sort A-Z")){
			careersMeetUs.ClickSortByAsc();
		}
		else if (selection.equals("Sort Z-A")){
			careersMeetUs.ClickSortByDesc();
		}
		else{
			System.out.println("Throws exception");
		}
	}
```