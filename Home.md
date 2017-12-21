Welcome to the MyReferences wiki!

<h1>JDK 1.8 Notes</h1>

<h2>VARG - Variable Length Arguments</h2>
Syntax: int ... args
> * A method can have “normal” parameters along with a variable-length parameter. However, the variable-length parameter must be the last parameter declared by the method. Can accept no value and values can be queried as regular array
> * There is one more restriction to be aware of: there must be only one varargs parameter.
````
Example: 
int doIt(int a, int b, double c, int ... vals)
````
### Final Keyword
syntax: final (variable, class or method)
> Use for declare named constant and prevent inheritance (Class Inheritance and Method Overriding).  

Example: final void meth() 

### Interface
syntax: interface InterfaceName
> * If access specifier is omitted, then interface will be available within the same package. 
> * Variables can be declared inside of interface declarations. They are implicitly final and static.

````
Example: 
public interface Car
````

**Nested Interface - Defined within scope of class**

Example: 

````
// This class contains a member interface.
class A {
 // this is a nested interface
 public interface NestedIF {
 boolean isNotNegative(int x);
 }
}
// B implements the nested interface.
class B implements A.NestedIF {...}
``````

**Default Interface Method**
> Addition of a default method will not cause preexisting code to break

````
default String getString() {
 return "Default String";
 }
````

**Static Methods in an interface**
> Like static methods in a class, a static method defined by an interface can be called independently of any object.

````
// This is a static interface method.
 static int getDefaultNumber() {
 return 0;
 }
````

