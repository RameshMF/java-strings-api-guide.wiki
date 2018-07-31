# String Basics
As we know Strings are widely used in Java programming, are a sequence of characters. In the Java programming language, strings are objects.

The Java platform provides the [java.lang.String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) class to create and manipulate strings.

## Create String object
There are two ways to create String object:
* By string literal
* By new keyword

### Using String Literal
Java String literal is created by using double quotes. 

For Example:
```java
String s="javaguides";  
```
Each time you create a string literal, the JVM checks the string constant pool first. If the string already exists in the pool, a reference to the pooled instance is returned. If string doesn't exist in the pool, a new string instance is created and placed in the pool. 

For example:
```java
String s1="javaguides";  
String s2="javaguides";//will not create new instance
```
To know more detail how the String Pool works on [Guide to Java String Constant Pool](http://www.javaguides.net/2018/07/guide-to-java-string-constant-pool.html)

Now the question is why java uses concept of string literal?

It's simple, to make Java more memory efficient (because no new objects are created if it exists already in string constant pool).

### Using new Keyword
Let's create simple example to demonstrate by creating String objects using new keyword.

```java
public static void main(String[] args) {
	String str = new String("Java Guides"); // create String object using new Keyword
	int length = str.length();
	System.out.println(" length of the string '" + str + "' is :: " + length);
}
```
Output:
```
 length of the string 'Java Guides' is :: 11
```

From above example, JVM will create a new string object in normal(non pool) heap memory and the literal "Java Guides" will be placed in the string constant pool. The variable _str_ will refer to the object in heap(non pool).

To create a String initialized by an array of characters, Here is an example:
```java
char chars[] = { 'a', 'b', 'c' };
String s = new String(chars);
```

Let's learn the String in depth by exploring all the String APIs with examples.

# Java String APIs with Examples
## The String Constructors
The String class supports several constructors.

* String() - Initializes a newly created String object so that it represents an empty character sequence.
* String(byte[] bytes) - Constructs a new String by decoding the specified array of bytes using the platform's default charset.
* String(byte[] bytes, Charset charset) - Constructs a new String by decoding the specified array of bytes using the specified charset.
* String(byte[] bytes, int offset, int length) - Constructs a new String by decoding the specified subarray of bytes using the platform's default charset.
* String(byte[] bytes, int offset, int length, Charset charset) - Constructs a new String by decoding the specified subarray of bytes using the specified charset.
* String(byte[] bytes, int offset, int length, String charsetName) - Constructs a new String by decoding the specified subarray of bytes using the specified charset.
* String(byte[] bytes, String charsetName) - Constructs a new String by decoding the specified array of bytes using the specified charset.
* String(char[] value) - Allocates a new String so that it represents the sequence of characters currently contained in the character array argument.
* String(char[] value, int offset, int count) - Allocates a new String that contains characters from a subarray of the character array argument.
* String(int[] codePoints, int offset, int count) - Allocates a new String that contains characters from a subarray of the Unicode code point array argument.
* String(String original) -  Initializes a newly created String object so that it represents the same sequence of characters as the argument; in other words, the newly created string is a copy of the argument string.
* String(StringBuffer buffer) - Allocates a new string that contains the sequence of characters currently contained in the string buffer argument.
* String(StringBuilder builder) - Allocates a new string that contains the sequence of characters currently contained in the string builder argument.

Let's learn few important String offered Constructors with examples.

1. To create an empty String, call the default constructor. For example,
```java
String s = new String();
```
will create an instance of String with no characters in it.

2. To create a String initialized by an array of characters, Here is an example:
```java
char chars[] = { 'a', 'b', 'c' };
String s = new String(chars);
```
This constructor initializes s with the string "abc".

3. We can specify a subrange of a character array as an initializer using the following constructor:
```java
String(char chars[ ], int startIndex, int numChars)
```
Here, startIndex specifies the index at which the subrange begins, and numChars specifies the number of characters to use. Here is an example:
```java
char chars[] = { 'a', 'b', 'c', 'd', 'e', 'f' };
String s = new String(chars, 2, 3);
```
This initializes s with the characters cde.

4. We can construct a String object that contains the same character sequence as another String object using this constructor:
```java
String(String strObj)
```
Here, strObj is a String object. Consider this example:
```java
// Construct one String from another.
class MakeString {
	public static void main(String args[]) {
		char c[] = { 'J', 'a', 'v', 'a' };
		String s1 = new String(c);
		String s2 = new String(s1);
		System.out.println(s1);
		System.out.println(s2);
	}
}
```
The output from this program is as follows:
```
Java
Java
```
As you can see, s1 and s2 contain the same string.

5. String class provides constructors that initialize a string when given a byte array. Two forms are shown here:
```java
String(byte chrs[ ])
String(byte chrs[ ], int startIndex, int numChars)
```
Here, _chrs_ specifies the array of bytes. The second form allows you to specify a subrange. In each of these constructors, the byte-to-character conversion is done by using the default character encoding of the platform. The following program illustrates these constructors:
```java
// Construct string from subset of char array.
class SubStringCons {
	public static void main(String args[]) {
		byte ascii[] = { 65, 66, 67, 68, 69, 70 };
		String s1 = new String(ascii);
		System.out.println(s1);
		String s2 = new String(ascii, 2, 3);
		System.out.println(s2);
	}
}
```
This program generates the following output:
```
ABCDEF
CDE
```
6. We can construct a _String_ from a _StringBuffer_ and StringBuilder using String constructors
```java
String(StringBuffer strBufObj)
String(StringBuilder strBuildObj)
```
Examples:
```java
String string = new String(new StringBuffer("JavaGuides"));
System.out.println(string);

String string2 = new String(new StringBuilder("JavaGuides"));
System.out.println(string2);
```
Output:
```
JavaGuides
JavaGuides
```
