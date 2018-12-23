Testng will need to be installed from the marketplace

A test-ng xml can be added to the project to help guide which tests are run.  The xml file will contain instructions that when ran will select which test runner(s) to run.


Right click the project and select file and type the name of the test-ng file with the extension .xml
Add required code

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name = "Cucumber Framework">
	<test name = "Cucumber Tests"  junit = "false">
		<classes>
			<class name = "runner.MainRunner" />
			<class name = "runner.MainRunner2" />
			
		</classes>	
	</test>
</suite>
```