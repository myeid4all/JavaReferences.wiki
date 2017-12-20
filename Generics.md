> The term generics means parameterized types and supports Type Safety. Because they enable you to create classes, interfaces, and methods in which the type of data upon which they operate is specified as a parameter. Using generics, it is possible to create a single class, for example, that automatically works with different types of data. You can declare more than one type parameter in a generic type. To specify two or moretype parameters, simply use a comma-separated list. 
>
You cannot use a primitive type, such as int or char.
A key point to understand about generic types is that a reference of one specific version of
a generic type is not type compatible with another version of the same generic type

>Syntax:
>
>class class-name\<type-param-list > { // …
>
>class-name\<type-arg-list > var-name = new class-name<type-arg-list >(cons-arg-list);

````
class Gen < T > {
	T ob; // declare an object of type T
	// Pass the constructor a reference to
	// an object of type T.
	Gen(T o) {
		ob = o;
	}
	// Return ob.
	T getob() {
		return ob;
	}
	// Show type of T.
	void showType() {
		System.out.println("Type of T is " +
			ob.getClass().getName());
	}
}
...
// Create a Gen reference for Integers.
Gen<Integer> iOb;

// Create a Gen object for Strings.
Gen<String> strOb = new Gen<String> ("Generics Test");
````
Here, T is the name of a type parameter. This name is used as a placeholder for the actual type that will be passed to Gen when an object is created. Whenever a type parameter is being declared, it is specified within angle brackets
The process of removing generic type information is called _**erasure**_.

**Bounded Types**

When specifying a type parameter, you can create an _**upper bound**_ that declares the superclass from which all type arguments must be derived. ``<T extends superclass>``. 
This specifies that T can only be replaced by superclass, or subclasses of superclass. Thus,
superclass defines an inclusive, upper limit.
>Example: class Stats\<T extends Number>

In addition to using a class type as a bound, you can also use an interface type. In fact,
you can specify multiple interfaces as bounds. Furthermore, a bound can include both a
class type and one or more interfaces. In this case, _**the class type must be specified first.**_
When a bound includes an interface type, only type arguments that implement that
interface are legal. When specifying a bound that has a class and an interface, or multiple
interfaces, _**use the & operator**_ to connect them. For example,
>class Gen\<T extends MyClass & MyInterface> { // ...
>
Here, T is bounded by a class called MyClass and an interface called MyInterface. Thus, any type argument passed to T must be a subclass of MyClass and implement MyInterface

**Wildcard Arguments**

It can’t be used to compare the average of an object of type Stats<Double> with the average of an object of type Stats<Short>. 

The wildcard argument is specified by the ?, and it represents an unknown type. Using a wildcard, here is one way to write the sameAvg( ) method:
````
// Determine if two averages are the same.
// Notice the use of the wildcard.
boolean sameAvg(Stats<?> ob) {
if(average() == ob.average())
 return true;
 return false;
}
````

**Bounded Wildcard argument**

A bounded wildcard specifies either an upper bound or a lower bound for the type argument. This enables you to restrict the types of objects upon which a method will operate. 
````
// This class holds an array of coordinate objects.
class Coords<T extends TwoD> {

// Demonstrate a bounded wildcard.
class BoundedWildcard {
static void showXY(Coords<?> c) {
...
static void showXYZ(Coords<? extends ThreeD> c) {
System.out.println("X Y Z Coordinates:");
...
static void showAll(Coords<? extends FourD> c) {
System.out.println("X Y Z T Coordinates:");
...
````

**Generic Method**

The type parameters are declared before the return type of the method. It is possible to create a generic method that is enclosed within a non-generic class.
````
// Determine if an object is in an array.
static <T extends Comparable<T>, V extends T> boolean isIn(T x, V[] y) {
 for(int i=0; i < y.length; i++)
   if(x.equals(y[i])) return true;
    return false;
}
...
// Use isIn() on Integers.
Integer nums[] = { 1, 2, 3, 4, 5 };
if(isIn(2, nums))
 System.out.println("2 is in nums");
...
 // Oops! Won't compile! Types must be compatible.
 // if(isIn("two", nums))
 // System.out.println("two is in strs");
}
````

**Generic Constructors**
````
class GenCons {
	private double val;
	 < T extends Number > GenCons(T arg) {
		val = arg.doubleValue();
	}
	void showval() {
		System.out.println("val: " + val);
	}
}
````

**Generic Interfaces**
Generic interfaces are specified just like generic classes
````
// A Min/Max interface.
interface MinMax < T extends Comparable < T >> {
	T min();
	T max();
}
...
// Now, implement MinMax
class MyClass<T extends Comparable<T>> implements MinMax<T> {
 T[] vals;
 ...

MyClass<Integer> iob = new MyClass<Integer>(inums);
````
Pay special attention to the way that the type parameter T is declared by MyClass and then
passed to MinMax. Because MinMax requires a type that implements Comparable, the
implementing class (MyClass in this case) must specify the same bound. Furthermore, once
this bound has been established, **_there is no need to specify it again in the implements clause._**

````
// This is wrong!
class MyClass<T extends Comparable<T>>
implements MinMax<T extends Comparable<T>> {
...
class MyClass implements MinMax<T> { // Wrong!
...
class MyClass implements MinMax<Integer> { // OK
````

**Generic Class Hierarchies**

Generic classes can be part of a class hierarchy in just the same way as a non-generic class.
Thus, a generic class can act as a superclass or be a subclass. The key difference between
generic and non-generic hierarchies is that in a generic hierarchy, any type arguments
needed by a generic superclass must be passed up the hierarchy by all subclasses.
````
// A simple generic class hierarchy.
class Gen<T> {
...
// A subclass of Gen.
class Gen2<T> extends Gen<T> {
...
// A subclass of Gen that defines a second
// type parameter, called V.
class Gen2<T, V> extends Gen<T> {
````

_**It is perfectly acceptable for a non-generic class to be the superclass of a generic subclass.**_

````
// A generic subclass.
class Gen<T> extends NonGen {
````

**Casting**

You can cast one instance of a generic class into another only if the two are otherwise
compatible and their type arguments are the same
> (Gen\<Integer>) iOb2 // legal

**Type Inference with Generics**
>MyClass\<Integer, String> mcOb = new MyClass<Integer, String>(98, "A String");

Preceding declaration can be rewritten as shown here:
>MyClass\<Integer, String> mcOb = new MyClass<>(98, "A String");

``

**Erasure**

When your Java code is compiled, all generic type information is removed (erased). This means replacing type parameters with their bound type, which is Object if no explicit bound is specified, and then applying the
appropriate casts (as determined by the type arguments) to maintain type compatibility with the types specified by the type arguments. The compiler also enforces this type compatibility. _**This approach to generics means that no type parameters exist at run time.**_

**Bridge Methods**

Occasionally, the compiler will need to add a bridge method to a class to handle situations in
which the type erasure of an overriding method in a subclass does not produce the same
erasure as the method in the superclass.
````
// A situation that creates a bridge method.
class Gen<T> {
T ob; // declare an object of type T
// Return ob.
T getob() {
 return ob;
}
...
// A subclass of Gen.
class Gen2 extends Gen<String> {
// A String-specific override of getob().
String getob() {
 System.out.print("You called String getob(): ");
 return ob;
}
````

**Generic Restrictions**

Type Parameters Can’t Be Instantiated
> ob = new T(); // Illegal!!!

Restrictions on Static Members
>No static member can use a type parameter declared by the enclosing class.
````
>// Wrong, no static variables of type T.
static T ob;
````

Generic Array Restrictions
>There are two important generics restrictions that apply to arrays. First, you cannot
instantiate an array whose element type is a type parameter. Second, you cannot create
an array of type-specific generic references.
````
// This statement is illegal.
// vals = new T[10]; // can't create an array of T
...
// Can't create an array of type-specific generic references.
// Gen<Integer> gens[] = new Gen<Integer>[10]; // Wrong!
...
// This is OK.
Gen<?> gens[] = new Gen<?>[10]; // OK
}
``````