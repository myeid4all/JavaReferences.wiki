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