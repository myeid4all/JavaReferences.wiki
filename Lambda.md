**Lambda Expressions** - 
anonymous function
that can be passed around: it doesn’t have a name, but it has a list of parameters, a body, a
return type, and also possibly a list of exceptions that can be thrown. 

New syntax elements that increase the expressive power of the language. Also referred as referred to as _**closures**_. In the process, they streamline the way that certain common constructs are implemented. The addition of lambda expressions also provided the catalyst for other new Java features, including the default method which lets you define default behavior for an interface method, and the method reference, which lets you refer to a method without executing it.
**Need not to write a method definition that’s used only once; the code is crisper and clearer because you don’t need to search to find the code you’re passing**


````
filterObjects(lstPerson, (Person p) -> p.getAge() > 70).forEach(System.out::println);
````

**Parallel Processing** - handling of for-each style operations, and the new stream API, which supports pipeline operations on data

Lambda Expressions are two constructs. The first is the lambda expression, itself. The second is the _**functional interface**_. Its an _**anonymous (that is, unnamed) method**_. However, this method is not executed on its own. Instead, it is used to implement a method defined by a functional interface and results in a form of anonymous class

````
class LambdaDemo {
public static void main(String args[])
{
MyNumber myNum; // declare an interface reference
// Here, the lambda expression is simply a constant expression.
// When it is assigned to myNum, a class instance is
// constructed in which the lambda expression implements
// the getValue() method in MyNumber.
myNum = () -> 123.45
// Call getValue(), which is provided by the previously assigned
// lambda expression.
System.out.println("A fixed value: " + myNum.getValue());

````
Parameterized Expressions
````
// Another functional interface.
interface NumericTest {
boolean test(int n);
}
...

// A lambda expression that tests if a number is even.
NumericTest isEven = (n) -> (n % 2)==0;
if(isEven.test(10)) System.out.println("10 is even");

````
>Notice that the type of n is not specified. Rather, its type is inferred from the context. In this case, its type is inferred from the parameter type of test( ) as defined by the NumericTest interface

It is also possible to explicitly specify the type of a parameter in a lambda expression
>(int n) -> (n % 2)==0

Here is an important point about multiple parameters in a lambda expression: If you
need to explicitly declare the type of a parameter, then all of the parameters must have
declared types. 
````
For example, this is legal:
(int n, int d) -> (n % d) == 0
But this is not:
(int n, d) -> (n % d) == 0
````
_**Block Lambdas**_
One key difference, however, is that you must explicitly use a return statement to return a value. This is necessary because a block lambda body does not represent a single expression.
````
// A block lambda that computes the factorial of an int value.
// A block lambda that computes the factorial of an int value.
interface NumericFunc {
	int func(int n);
}
class BlockLambdaDemo {
	public static void main(String args[]) {
		// This block lambda computes the factorial of an int value.
		NumericFunc factorial = (n)->{
			int result = 1;
			for (int i = 1; i <= n; i++)
				result = i * result;
			return result;
		};
		System.out.println("The factoral of 3 is " + factorial.func(3));
		System.out.println("The factoral of 5 is " + factorial.func(5));
	}
}
````
When a return statement occurs within a lambda expression, it simply causes a return from the lambda. It
does not cause an enclosing method to return.

**A lambda expression, itself, cannot specify type parameters. Thus, a lambda expression cannot be generic.** However, the functional interface associated with a lambda expression can be generic. 
````
// Use a generic functional interface with lambda expressions.
// A generic functional interface.
interface SomeFunc < T > {
	T func(T t);
}
class GenericFunctionalInterfaceDemo {
	public static void main(String args[]) {
		// Use a String-based version of SomeFunc.
		SomeFunc < String > reverse = (str)->{
			String result = "";
			int i;
			for (i = str.length() - 1; i >= 0; i--)
				result += str.charAt(i);
			return result;
		};
		System.out.println("Lambda reversed is " + reverse.func("Lambda"));
       }
}
````

**Lambda Exceptions**
A lambda expression can throw an exception. However, it if throws a checked exception, then that exception must be compatible with the exception(s) listed in the throws clause of the abstract method in the functional interface.
````
interface DoubleNumericArrayFunc {
   double func(double[] n) throws EmptyArrayException;
}
````
**Variable Capture**
>Lambda expression can use an instance or static variable defined by its enclosing class.A lambda expression also has access to this (both explicitly and implicitly), which refers to the invoking instance of the lambda expression’s enclosing class. Thus, a lambda expression can obtain or set the value of an instance or static variable and call a method defined by its enclosing class.

When lambda expression uses a local variable from its enclosing scope, a special situation is created that is referred to as a **variable capture**. In this case, a lambda expression may only use local variables that are effectively final. There is no need to explicitly declare such a variable as final
>It is important to understand that a local variable of the enclosing scope cannot be modified by the lambda expression
````
// A local variable that can be captured.
int num = 10;
MyFunc myLambda = (n)->{
	// This use of num is OK. It does not modify num.
	int v = num + n;
	// However, the following is illegal because it attempts
	// to modify the value of num.
	// num++;
}
````
**Method References** 

A method reference provides a way to refer to a method without executing it. When evaluated, a method reference also creates an instance of the functional interface.

_Method References to static Methods_
> ClassName::methodName
````
// A functional interface for string operations.
interface StringFunc {
  String func(String n);
}
...
// This class defines a static method called strReverse().
class MyStringOps {
  // A static method that reverses a string.
  static String strReverse(String str) {
  ...
  }
}
...
class MethodRefDemo {
  // This method has a functional interface as the type of
  // its first parameter. Thus, it can be passed any instance
  // of that interface, including a method reference.
  static String stringOp(StringFunc sf, String s) {
    return sf.func(s);
  }
}
...
// Here, a method reference to strReverse is passed to stringOp().
outStr = stringOp(MyStringOps::strReverse, inStr);

````
_Method References to Instance Methods_

Instance method on a specific object, use this basic syntax: 
>objRef::methodName
````
// Create a MyStringOps object.
MyStringOps strOps = new MyStringOps( );
// Now, a method reference to the instance method strReverse
// is passed to stringOp().
outStr = stringOp(strOps::strReverse, inStr);
````
Instance method on a Class, use this basic syntax: 
>ClassName::instanceMethodName

**Constructor References**

Syntax
>classname::new
````
// MyFunc is a functional interface whose method returns MyClass
interface MyFunc {
 MyClass func(int n);
}
...
class MyClass {
	private int val;
	// This constructor takes an argument.
	MyClass(int v) {
		val = v;
	}
	// This is the default constructor.
	MyClass() {
		val = 0;
	}
	// ...
	int getVal() {
		return val;
	};
}
...
// Create a reference to the MyClass constructor. Because func() in MyFunc takes an argument, 
//new refers to the parameterized constructor in MyClass, not the default constructor.
MyFunc myClassCons = MyClass::new;
// Create an instance of MyClass via that constructor reference.
MyClass mc = myClassCons.func(100);

...
//Use of Generics 
// Create a reference to the MyClass<T> constructor.
MyFunc<Integer> myClassCons = MyClass<Integer>::new;
````
**Predefined Functional Interface**
![](https://github.com/myeid4all/MyReferences/blob/master/PreDefinedFunctionalInterface.png)

````
Function<Integer, Integer> factorial = (n) -> {
  int result = 1;
  for(int i=1; i <= n; i++)
   result = i * result;
  return result;
};
...
System.out.println("The factoral of 3 is " + factorial.apply(3));
````
