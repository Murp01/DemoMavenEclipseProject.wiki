### What is JavascriptExecutor?

After typing Javascript, clicking ctrl+space a list of interfaces that can be used will be displayed.

![](https://github.com/Murp01/Images/blob/master/CucumberMavenWiki/JSECtrl%26Space.PNG)



Typing '.' outside of the parenthesis will display all the JavascriptExecutor commands.

![](https://github.com/Murp01/Images/blob/master/CucumberMavenWiki/JSE.commands.PNG)


JavascriptExecutor method that will click on a page element.


```
	public void jsClickOnTitle03(){
		((JavascriptExecutor)driver).executeScript("arguments[0].click()", Title03);
	}
```
