## Packages
The developer defines package same as we do it in Java but here we have some extra features like global pattern matching. 


### Rules
1. Package definition cannot start with wildchar "*".
2. If developer defining class then it must end with _.class_ extension. ("org.pojotester.testing.mypack.MyClass.class")

### Example
* "org.pojotester.testing.mypack"
* "org.pojotester.testing.mypack.MyClass.class"
* "org.**.mypack"
* "org.pojo*.testing.mypack"
* "org.pojotester.testing.mypack.?yClass.class" 

