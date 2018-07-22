### Import class

### Import class from current project

Type 'import' below the package declaration at the top of the page and follow it up with the name of the package and the class.

```
import careerspageObjects.CareersCommon;
```

### Calling a method from the imported class

To call a class we must first instantiate a new object of that class (don't forget a class is a blueprint, so we need to create an object of the class from the blueprint, and from there we can call the method).

Instantiated class

```
		CareersCommon careersCommon = new CareersCommon(driver);
```

That's right... I've added the driver object into the parameters