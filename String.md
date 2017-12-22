**String Functions**
````
int length()
String toString() && valueOf()
String valueOf(char chars[ ], int startIndex, int numChars)
char charAt(int where)
void getChars(int sourceStart, int sourceEnd, char target[ ], int targetStart)
byte[] getBytes()
char[] toCharArray()
boolean equals(Object str)
boolean regionMatches(int startIndex, String str2, int str2StartIndex, int numChars)
boolean startsWith(String str)
boolean endsWith(String str)
int compareTo(String str)
  Less than zero The invoking string is less than str.
  Greater than zero The invoking string is greater than str.
  Zero The two strings are equal
int indexOf(int ch)
int lastIndexOf(int ch)
String substring(int startIndex, int endIndex)
String concat(String str)
String replace(char original, char replacement)
String trim()
String toLowerCase() / toUpperCase()
````

**Join** (JDK 1.8)
>It is used to concatenate two or more strings, separating each string with a delimiter, such as a space or a comma.
````
static String join(CharSequence delim, CharSequence . . . strs)
````
**Regular Expression**
>Returns true if the invoking string matches the regular expression passed in regExp. Otherwise, returns false
````
boolean matches(string regExp)
````
**StringBuffer**
> The default constructor (the one with no parameters) reserves room for 16 characters without reallocation
````
StringBuffer( )
StringBuffer(int size)
StringBuffer(String str)
StringBuffer(CharSequence chars)
````
Methods
````
int length()
int capacity()
void ensureCapacity(int minCapacity) - preallocate room for a certain number of characters after a StringBuffer has
been constructed

````
