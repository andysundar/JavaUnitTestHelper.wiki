This framework is built by keeping flexibility in mind. It has only [byte buddy](http://bytebuddy.net) as a runtime dependency. A developer is not forced to use any specific testing framework (like JUnit, TestNG, etc.) and need to write a minimum number of line of code to achieve a greater result. In other words little boilerplate code for unit testing. 

### Example

```Java
@Test
public void testMyClassTest01() {
 String []packagesToScan = {"org.pojotester.testing.mypack.dto.Test01.class"};
 List<AssertObject<?>> assertObjects = assertObjectCreator.getAssertObjects(packagesToScan);
 assertFalse(assertObjects.isEmpty());
  for(AssertObject<?> assertObject : assertObjects) {
	assertEquals(assertObject.getClassFieldName(),
          assertObject.getExpectedValue(), assertObject.getReturnedValue());
  }
}

