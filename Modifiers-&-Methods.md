**The transient and volatile Modifiers**
>When an instance variable is declared as transient, then its value need not persist when
an object is stored. For example:
````
class T {
transient int a; // will not persist
int b; // will persist
}
````
Here, if an object of type T is written to a persistent storage area, the contents of a would
not be saved, but the contents of b would.
The volatile modifier tells the compiler that the variable modified by volatile can be
changed unexpectedly by other parts of your program. One of these situations involves
multithreaded programs. In a multithreaded program, sometimes two or more threads
share the same variable. For efficiency considerations, each thread can keep its own, private
copy of such a shared variable.

**instanceof**
>_objref instanceof type_
>
>Here, objref is a reference to an instance of a class, and type is a class type. If objref is of
the specified type or can be cast into the specified type, then the instanceof operator
evaluates to true. Otherwise, its result is false. Thus, instanceof is the means by which your
program can obtain run-time type information about an object.

**Native Methods**
>Occasionally you may want to call a subroutine that is written in a
language other than Java. Typically, such a subroutine exists as executable code for the
CPU and environment in which you are working—that is, native code.
````
// declare native method
public native void test() ;
// load DLL that contains static method
static {
System.loadLibrary("NativeDemo");
}
````

**Assert**
>At run time, if the condition is true, no other
action takes place. However, if the condition is false, then an AssertionError is thrown.
The assert keyword has two forms. The first is shown here:
````
assert condition;
assert condition: expr ;
````

In this version, expr is a value that is passed to the AssertionError constructor. This value is
converted to its string format and displayed if an assertion fails.

One important point to understand about assertions is that you must not rely on them
to perform any action actually required by the program
````
assert (n = getnum()) > 0; // This is not a good idea!
````

**Static Import**
>By following import with the keyword static, an import statement can be used to
import the static members of a class or interface. When using static import, it is possible
to refer to static members directly by their names, without having to qualify them with the
name of their class.
````
// Use static import to bring sqrt() and pow() into view.
import static java.lang.Math.sqrt;
import static java.lang.Math.pow;
````

**Invoking Overloaded Constructors Through this( )**
````
class MyClass {
	int a;
	int b;
	// initialize a and b individually
	MyClass(int i, int j) {
		a = i;
		b = j;
	}
	// initialize a and b to the same value
	MyClass(int i) {
		this(i, i); // invokes MyClass(i, i)
	}
	// give a and b default values of 0
	MyClass() {
		this(0); // invokes MyClass(0)
	}
}
````
