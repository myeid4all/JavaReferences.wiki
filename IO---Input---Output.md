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
