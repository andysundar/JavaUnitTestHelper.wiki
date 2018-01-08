This framework is built by keeping flexibility in mind. It has only [byte buddy](http://bytebuddy.net) as a runtime dependency. A developer is not forced to use any specific testing framework (like JUnit, TestNG, etc.) and need to write a minimum number of line of code to achieve a greater result. In other words little boilerplate code for unit testing. 
Below is an example of unit testing code. 
### Example

```Java
@Before
public void setup() {
 assertObjectCreator = new AssertObjectCreator();// same as "new AssertObjectCreator(false);"
}

@Test
public void testMyClassTest01() {
 String []packagesToBeScanned = {"org.pojotester.testing.mypack.dto.Test01.class"};
 List<AssertObject<?>> assertObjects = assertObjectCreator.getAssertObjects(packagesToBeScanned);
 assertFalse(assertObjects.isEmpty());
  for(AssertObject<?> assertObject : assertObjects) {
	assertEquals(assertObject.getClassFieldName(),
          assertObject.getExpectedValue(), assertObject.getReturnedValue());
  }
}
```
The above code will load _Test01_ class for unit testing and return assert objects for verifications. 

In subsequent pages, I will be explaining you about how you could define the _**packages**_, which _AssertionObjectCreator_  _**constructor**_ should be used, how to use _**class level annotations**_ to ignore/mark a class for testing, how to use _**field level annotations**_ to ignore or define custom values for unit testing, and how to use _**method level annotations**_ to define an object creator method or map read (getter) / write (setter) method with the field to meet your requirement. 