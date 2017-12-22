**Process**
The abstract Process class encapsulates a process—that is, an executing program.

**Runtime**
The Runtime class encapsulates the run-time environment. You cannot instantiate a Runtime object. However, you can get a reference to the current Runtime object by calling the static method Runtime.getRuntime( ).

_![](https://github.com/myeid4all/MyReferences/blob/master/images/RunTime-Methods.png)_

````
Runtime r = Runtime.getRuntime();
long mem1, mem2;
Integer someints[] = new Integer[1000];
System.out.println("Total memory is: " + r.totalMemory());
mem1 = r.freeMemory();
System.out.println("Initial free memory: " + mem1);
r.gc();
mem1 = r.freeMemory();
System.out.println("Free memory after garbage collection: " + mem1);
````
**Executing Other Programs**
>The exec( ) method returns a Process object, which can then be used to control how your Java program interacts with this new running process. The following example uses exec( ) to launch notepad, Windows’ simple text editor.
````
// Demonstrate exec().
class ExecDemo {
	public static void main(String args[]) {
		Runtime r = Runtime.getRuntime();
		Process p = null;
		try {
			p = r.exec("notepad");
		} catch (Exception e) {
			System.out.println("Error executing notepad.");
		}
	}
}
````

**ProcessBuilder**
> ProcessBuilder provides another way to start and manage processes. ProcessBuilder offers more control over the processes. For example, you can set the current working directory.
````
ProcessBuilder(List<String> args)
ProccessBuilder(String ... args)
````
**System**
> The System class holds a collection of static methods and variables. The standard input, output, and error output of the Java run time are stored in the in, out, and err variables.

**Environment Properties**
>System.getProperty("user.dir")

![](https://github.com/myeid4all/MyReferences/blob/master/images/EnviornmentProperties.png)

**Compiler**
>The Compiler class supports the creation of Java environments in which Java bytecode is compiled into executable code rather than interpreted.

