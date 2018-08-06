### What is an absolute path

The absolute path the path from the c:/ drive all the way to the file itself.  For example:

C:\\Webdrivers\\chromedriver_win32\\chromedriver.exe

### What is relative path?

The relative path is from the cwd (current working directory) to the file.  To use this you need to navigate using the following:

* 

### What path is being used for my framework?


```
	protected WebDriver getDriver(){
		if (driver == null){
			System.setProperty("webdriver.chrome.driver", "src\\test\\resources\\Webdrivers\\chromedriver_win32\\chromedriver.exe");
			driver = new ChromeDriver();
		}
		return driver;
	}
```