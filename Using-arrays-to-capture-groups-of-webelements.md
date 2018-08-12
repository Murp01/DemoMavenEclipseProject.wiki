## What are arrays and how are they useful?

## Create a list of same type webelements and iterate through them to identify visible elements

CucumberMaster, I have a test whereby a search term is entered into a website's input box and the results are filtered to the side.  I am struggling to find a way to identify only the visible elements on the page.  When I try to search elements my test will locate both hidden and visible elements.  If you can help me you would mend my broken spirit.

Pleb, your prayers have been answered as I have decided to help you solve this ridiculously easy conundrum.  The first thing we need to do is create a list that captures all the webelements both hidden and visible:
```
List<WebElement> returnProfile = driver.findElements(By.cssSelector("span[class='listCta__subtitle listCta__subtitle--top ellipsis']"));
```	
 

