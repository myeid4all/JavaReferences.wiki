Enumeration are names constants that are class type and can't be instantiated. Each is implicitly declared as a public, static final member of enum Class. First, an enumeration can’t inherit another class. Second, an enum cannot be a superclass.
>Syntax: enum objName
```
// An enumeration of apple varieties.
enum Apple {
Jonathan, GoldenDel, RedDel, Winesap, Cortland
}

Refer enum constants by Class name
Apple en = Apple.GoldenDel;
// Use an enum to control a switch statement.
switch(ap) {
case Jonathan:
// ...
case Winesap:
// ...
```
**values( ) and valueOf( ) Methods**
All enumerations automatically contain two predefined methods: values( ) and valueOf( ).
> Syntax: 
```
public static enum-type [ ] values( )
public static enum-type valueOf(String str )

Example: 
Apple.values();
Apple.valueOf("Winesap");
```
The values( ) method returns an array that contains a list of the enumeration constants. The valueOf( ) method returns the enumeration constant whose value corresponds to the string passed in str.

Each enumeration constant is an object of its enumeration type. Thus, when you define a constructor for an enum, the constructor is called when each enumeration constant is created. Also, each enumeration constant has its own copy of any instance variables defined by the enumeration.
```
// Use an enum constructor, instance variable, and method.
enum Apple {
Jonathan(10), GoldenDel(9), RedDel(12), Winesap(15), Cortland(8);
private int price; // price of each apple
// Constructor
Apple(int p) { price = p; }
int getPrice() { return price; }
}
```
When the variable ap is declared in main( ), the constructor for Apple is called once for each constant that is specified. Notice how the arguments to the constructor are specified, by putting them inside parentheses after each constant. Also supports default constructor if no value was specified for enum constant.

>Ex: Apple.Winesap.getPrice()
>

**ordinal value** - Represents enum ordinal value that starts from zero 
