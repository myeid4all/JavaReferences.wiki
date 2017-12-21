**Lambda Expressions** - New syntax elements that increase the expressive power of the language. Also referred as referred to as _**closures**_. In the process, they streamline the way that certain common constructs are implemented. The addition of lambda expressions also provided the catalyst for other new Java features, including the default method which lets you define default behavior for an interface method, and the method reference, which lets you refer to a method without executing it.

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