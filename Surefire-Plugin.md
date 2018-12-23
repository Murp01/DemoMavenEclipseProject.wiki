Surefire plugin can point the POM towards a testng.xml file while running the project from the command line.

Open cmd > go to the project's directory > type the following command "mvn clean compile test" the project will run from the POM, the POM will find surefire, surefire will point to testng.xml, testng.xml will point to the testrunners, testrunners will point at the features.