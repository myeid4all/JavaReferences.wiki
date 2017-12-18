**Streams**
> Java programs perform I/O through streams. A stream is an abstraction that either produces or consumes information. A stream is linked to a physical device by the Java I/O system. Java implements streams within class hierarchies defined in the java.io package.

**Byte Streams and Character Streams**
> Byte streams provide a convenient means for handling input and output of bytes. Byte streams are used, for example, when reading or writing binary data. Character streams provide a convenient means for handling input and output of characters. They use Unicode and, therefore, can be internationalized.

**Byte Stream Classes**
Byte streams are defined by using two class hierarchies. At the top are two abstract classes: InputStream and OutputStream. Each of these abstract classes has several concrete subclasses that handle the differences among various devices, such as disk files, network connections, and even memory buffers

![ByteStream Classes](https://github.com/myeid4all/MyReferences/blob/master/images/JavaBytStream.png)


**Character Stream Classes**
Character streams are defined by using two class hierarchies. At the top are two abstract classes: Reader and Writer. These abstract classes handle Unicode character streams. Java has several concrete subclasses of each of these.

![Character Stream Classes](https://github.com/myeid4all/MyReferences/blob/master/images/JavaCharStream.png)

System.in is an object of type InputStream; System.out and System.err are objects of type PrintStream. These are byte streams, even though they are typically used to read and write characters from and to the console.

To obtain a characterbased stream that is attached to the console, wrap System.in in a BufferedReader object. One of its concrete subclasses is InputStreamReader, which converts bytes to characters.

> BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

````
class BRRead {
	public static void main(String args[])throws IOException{
		char c;
		BufferedReader br = new
			BufferedReader(new InputStreamReader(System.in));
		System.out.println("Enter characters, 'q' to quit.");
		// read characters
		do {
			c = (char)br.read();
			System.out.println(c);
		} while (c != 'q');
	}
}

To read a line use str = br.readLine();
````

**File Close **
>The first is the traditional
approach, in which close( ) is called explicitly when the file is no longer needed. This is
the approach used by all versions of Java prior to JDK 7 and is, therefore, found in all
pre-JDK 7 legacy code. The second is to use the try-with-resources statement added by
JDK 7, which automatically closes a file when it is no longer needed. In this approach,
no explicit call to close( ) is executed.
````
try (resource-specification) {
// use the resource
}
````
>The try-with-resources statement can be used only with those resources that implement
the AutoCloseable interface defined by java.lang. This interface defines the close( ) method.

`````
// The following code uses a try-with-resources statement to open
// a file and then automatically close it when the try block is left.
try (FileInputStream fin = new FileInputStream(args[0])) {
		do {
			i = fin.read();
			if (i != -1)
				System.out.print((char)i);
		} while (i != -1);
	}
catch (FileNotFoundException e) {
	System.out.println("File Not Found.");
}
catch (IOException e) {
}

`````
It is important to understand that the resource declared in the try statement is implicitly
final. This means that you can’t assign to the resource after it has been created. Also, the
scope of the resource is limited to the try-with-resources statement
````
// Open and manage two files via the try statement.
try (FileInputStream fin = new FileInputStream(args[0]);
FileOutputStream fout = new FileOutputStream(args[1]))
````


