**Comparable Interface**
Objects of classes that implement Comparable can be ordered. In other words, classes that implement Comparable contain objects that can be compared in some meaningful manner.
> int compareTo(T obj)

**Appendable Interface**
Objects of a class that implements Appendable can have a character or character sequences appended to it.
> Appendable append(char ch) throws IOException
>
>Appendable append(CharSequence chars) throws IOException
>
>Appendable append(CharSequence chars, int begin, int end) throws IOException

**Iterable Interface**
Iterable must be implemented by any class whose objects will be used by the for-each version of the for loop.
> Iterator<T> iterator( )
> default void forEach(Consumer<? super T> action) (JDK 1.8)

**AutoCloseable Interface
AutoCloseable provides support for the try-with-resources statement, which implements what is sometimes referred to as automatic resource management (ARM). The try-with-resources statement automates the process of releasing a resource (such as a stream) when it is no longer needed.
