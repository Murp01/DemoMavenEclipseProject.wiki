### What is an absolute path

The absolute path the path from the c:/ drive all the way to the file itself.  For example:

C:\\Webdrivers\\chromedriver_win32\\chromedriver.exe

### What is relative path?

The relative path is from the cwd (current working directory) to the file.  To use this you need to navigate using the following:

* If the file is in the cwd then no file path is needed.  (chromedriver.exe)
* If the file is in a directory within the same cwd then start with the directory name.  (chromedriver_wind32\\chromedriver.exe)
* If the file is in a directory above the cwd then step back using ../ (..//chromedriver.exe)
* If the file is in a directory further up from the cwd then repeat the step back (..//..//chromedriver.exe)
* If the file is further down you can opt to start the filepath from the root (src\\test\\resources\\webdrivers\\chromedriver_32\\chromedriver.exe)


### What path is being used for my framework?

We are starting from the root.


```
	protected WebDriver getDriver(){
		if (driver == null){
			System.setProperty("webdriver.chrome.driver", "src\\test\\resources\\Webdrivers\\chromedriver_win32\\chromedriver.exe");
			driver = new ChromeDriver();
		}
		return driver;
	}
```

### Alternative method

### Dynamic webdriver path

The following method is handy for version control when the user stores the webdrivers in the user directory.  The following code uses the getproperty method to get the name of the user directory and ameds the path with the location of the webdriver from the "src" folder

```
	@Before()
	public void setup() throws IOException {
		System.setProperty("webdriver.chrome.driver", Paths.get(System.getProperty("user.dir"))
				.toRealPath() + "\\src\\test\\java\\resources\\other\\chromedriver.exe");
		this.driver = new ChromeDriver();
		this.driver.manage().window().maximize();
		this.driver.manage().timeouts().pageLoadTimeout(123, TimeUnit.SECONDS);
	}
```


