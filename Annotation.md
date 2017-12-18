Enables to embed supplemental information into a source file. This information, called an annotation, does not change the
actions of a program. Classes, methods, fields, parameters, and enum constants can be annotated. Even an annotation can be annotated.
In all cases, the annotation precedes the rest of the declaration
>@ that precedes the keyword interface. This tells the compiler that an annotation type is being declared. Annotation cannot include an extends clause. However, all annotation types automatically extend the Annotation interface.
It is declared within the **java.lang.annotation package**

````
// A simple annotation type.
@interface MyAnno {
String str();
int val();
}

// Annotate a method.
@MyAnno(str = "Annotation Example", val = 100)
public static void myMeth() { // ...
````

**Retention Policy**
>A retention policy determines at what point an annotation is discarded. Java defines three
such policies, which are encapsulated within the java.lang.annotation.RetentionPolicy
enumeration. They are 
* **SOURCE** is retained only in the source file and is discarded during compilation.
* **CLASS** is stored in the .class file during compilation. However, it is not available through the JVM during run time.
* **RUNTIME** is stored in the .class file during compilation and is available through the JVM during run time.
````
@Retention(RetentionPolicy.RUNTIME)
````
**Obtaining Annotations at Run Time by Use of Reflection**
>Reflection is the feature that enables information about a class to be obtained at run time. The reflection API is contained in the java.lang.reflect package.
>
Steps
1. The first step to using reflection is to obtain a Class object that represents the class
whose annotations you want to obtain.
2. Once class is obtained, use its methods to obtain information about the various items declared by the class, including its annotations. If you want to obtain the annotations associated with a specific item declared within a class, you must first obtain an object that represents that item.

>Syntax: Method getMethod(String methName, Class<?> ... paramTypes)
3. From a Class, Method, Field, or Constructor object, you can obtain a specific annotation associated with that object by calling getAnnotation( ). Here, annoType is a Class object that represents the annotation in which you are interested.
The method returns a reference to the annotation. Using this reference, you can obtain thevalues associated with the annotation’s members. Its general form is shown here:

````
<A extends Annotation> getAnnotation(Class<A> annoType)

// Annotate a method.
@MyAnno(str = "Annotation Example", val = 100)
public static void myMeth() {
	Meta ob = new Meta();
	// Obtain the annotation for this method
	// and display the values of the members.
	try {
		// First, get a Class object that represents
		// this class.
		Class <  ?  > c = ob.getClass();
		// Now, get a Method object that represents
		// this method.
		Method m = c.getMethod("myMeth");
		// Next, get the annotation for this class.
		MyAnno anno = m.getAnnotation(MyAnno.class);
		// Finally, display the values.
		System.out.println(anno.str() + " " + anno.val());
	} catch (NoSuchMethodException exc) {
		System.out.println("Method Not Found.");
	}
}

@MyAnno(str = "Two Parameters", val = 19)
public static void myMeth(String str, int i) {
...
  // Here, the parameter types are specified.
  Method m = c.getMethod("myMeth", String.class, int.class);
}

````
Notice the expression MyAnno.class. This expression evaluates to a Class object of type MyAnno, the annotation. This construct is called a **_class literal._** You can use this type of expression whenever a Class object of a known class is needed.


**Obtaining All Annotations**
>You can obtain all annotations that have RUNTIME retention that are associated with an
item by calling getAnnotations( ) on that item. It has this general form:
>
Annotation[ ] getAnnotations( )
>
It returns an array of the annotations. getAnnotations( ) can be called on objects of type
Class, Method, Constructor, and Field, among others.
````
Annotation annos[] = ob.getClass().getAnnotations();
annos = m.getAnnotations();
````
_**The methods getAnnotation( ) and getAnnotations( ) are defined by the AnnotatedElement interface**_

Additional methods available in AnnotatedElement interface are Annotation[ ] getDeclaredAnnotations( ), getAnnotationsByType( ), getDeclaredAnnotationsByType( ) and boolean isAnnotationPresent(Class<? extends Annotation> annoType)

It returns true if the annotation specified by annoType is associated with the invoking object. It returns false otherwise

**Default Values**
>type member( ) default value ;

**Marker Annotation**
>A marker annotation is a special kind of annotation that contains no members. Its sole purpose is to mark an item. The best way to determine if a marker annotation is present is to use the method isAnnotationPresent( )

````
// A marker annotation.
 @ Retention(RetentionPolicy.RUNTIME)
 @ interface MyMarker {}


class Marker {
	// Annotate a method using a marker.
	// Notice that no ( ) is needed.
	 @ MyMarker
	public static void myMeth() {
		Marker ob = new Marker();
		try {
			Method m = ob.getClass().getMethod("myMeth");
			// Determine if the annotation is present.
			if (m.isAnnotationPresent(MyMarker.class))
				System.out.println("MyMarker is present.");
		} catch (NoSuchMethodException exc) {
			System.out.println("Method Not Found.");
		}
	}
}
````

**Single-Member Annotations**
>A single-member annotation contains only one member. It works like a normal annotation except that it allows a shorthand form of specifying the value of the member. When only one member is present, you can simply specify the value for that member when the annotation is applied—you don’t need to specify the name of the member. However, in order to use this shorthand, the name of the member must be _**value**_.

**Built-In Annotations**
Java defines many built-in annotations. Most are specialized, but nine are general purpose. Of these, four are imported from java.lang.annotation: @Retention, @Documented, @Target, and @Inherited. Five—@Override, @Deprecated, @FunctionalInterface, @SafeVarargs, and @SuppressWarnings—are included in java.lang.

**@Target**
The @Target annotation specifies the types of items to which an annotation can be applied

````
Target Constant - Annotation Can Be Applied To
ANNOTATION_TYPE Another annotation
CONSTRUCTOR Constructor
FIELD Field
LOCAL_VARIABLE Local variable
METHOD Method
PACKAGE Package
PARAMETER Parameter
TYPE Class, interface, or enumeration
TYPE_PARAMETER Type parameter (Added by JDK 8.)
TYPE_USE Type use (Added by JDK 8.)
````
> @Target( { ElementType.FIELD, ElementType.LOCAL_VARIABLE } )
>
If you don't use @Target, then, except for type parameters, the annotation can be used on any declaration.

**@Inherited**
>@Inherited is a marker annotation that can be used only on another annotation declaration. Furthermore, it affects only annotations that will be used on class declarations. @Inherited causes the annotation for a superclass to be inherited by a subclass. 

**@FunctionalInterface**
>@FunctionalInterface is a marker annotation added by JDK 8 and designed for use on
interfaces. It indicates that the annotated interface is a functional interface. A functional
interface is an interface that _**contains one and only one abstract method**_. Functional interfaces
are used by **_lambda_** expressions.

**Type Annotations**
>Annotations were originally allowed only on declarations. However, with the advent of JDK 8, annotations can also be specified in most cases in which a type is used. This expanded aspect of annotations is called type annotation. For example, you can annotate the return type of a method, the type of this within a method, a cast, array levels, an inherited class, and a throws clause. You can also annotate generic types, including generic type parameter bounds and generic type arguments.
>
A type annotation must include **ElementType.TYPE_USE** as a target. Type annotations are important because they enable tools to perform additional checks on code to help prevent errors. Understand that, as a general rule, _**javac**_ will not perform these checks, itself. A **_separate tool_** is used for this purpose, although such a tool might operate as a _**compiler plug-in**_.

Beginning with JDK 8, _**you can explicitly declare this as the first parameter to a method**_. In this declaration, the type of this must be the type of its class; for example:
````
class SomeClass {
int myMeth(SomeClass this, int i, int j) { // ...
````
**Annotate the return type and method declaration**
````
// Annotate the return type.
public @TypeAnno Integer f2(int j, int k) {
return j+k;
}
// Annotate the method declaration.
public @Recommended Integer f3(String str) {
return str.length() / 2;
}
````
One other thing about annotating a method return type: You cannot annotate a return type of **_void_**. If the annotation has the ElementType.TYPE_USE target, then the type is annotated. If it has ElementType_FIELD as a target, then the field is annotated

**Repeating Annotations**
>Another new JDK 8 annotation feature enables an annotation to be repeated on the same element. This is called repeating annotations. For an annotation to be repeatable, it must be annotated with the @Repeatable annotation, defined in java.lang.annotation. Its value field specifies the container type for the repeatable annotation. The container is specified as an annotation for which the value field is an array of the repeatable annotation type. Thus, to create a repeatable annotation, you must create a container annotation and then specify that annotation type as an argument to the @Repeatable annotation.
>
To access the repeated annotations using a method such as getAnnotation( ), you will use the container annotation, not the repeatable annotation
>
````
// Make MyAnno repeatable.
 @ Retention(RetentionPolicy.RUNTIME)
 @ Repeatable(MyRepeatedAnnos.class)
 @ interface MyAnno {
	String str()default"Testing";
	int val()default9000;
}
// This is the container annotation.
 @ Retention(RetentionPolicy.RUNTIME)
 @ interface MyRepeatedAnnos {
	MyAnno[]value();
}
class RepeatAnno {
	// Repeat MyAnno on myMeth().
	 @ MyAnno(str = "First annotation", val = -1)
	 @ MyAnno(str = "Second annotation", val = 100)
	public static void myMeth(String str, int i)

...
     // Display the repeated MyAnno annotations.
     Annotation anno = m.getAnnotation(MyRepeatedAnnos.class);
````

Another way to obtain the repeated annotations is to use one of the new methods added to AnnotatedElement by JDK 8, which can operate directly on a repeated annotation. These are getAnnotationsByType( ) and getDeclaredAnnotationsByType( ).
````
Annotation[] annos = m.getAnnotationsByType(MyAnno.class);
````

**Some Restrictions**
>
There are a number of restrictions that apply to annotation declarations. First, no
annotation can inherit another. Second, all methods declared by an annotation must
be without parameters. Furthermore, they must return one of the following:
* A primitive type, such as int or double
* An object of type String or Class
* An enum type
* Another annotation type
* An array of one of the preceding types
* Annotations cannot be generic. In other words, they cannot take type parameters.

