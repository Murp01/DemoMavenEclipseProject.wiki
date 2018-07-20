### Setting up Chromedriver

### Set up with setproperty method

```	
        public void LaunchChrome() {
		System.setProperty("webdriver.chrome.driver","C:\\WebDrivers\\chromedriver.exe");
		WebDriver driver = new ChromeDriver();
		driver.get("http://www.google.com");
	}
```

### Set up in environment variables


### Using Switch Statement to select WebDriver 