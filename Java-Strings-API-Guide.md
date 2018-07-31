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
## String Methods
### charAt(int index)
To extract a single character from a _String_, you can refer directly to an individual character via the _charAt( )_ method.

**Example 1:** Returns the char value at the specified index of this string. The first char value is at index 0.
```java
String str = "Welcome to string handling guide";
char ch1 = str.charAt(0);
char ch2 = str.charAt(5);
char ch3 = str.charAt(11);
char ch4 = str.charAt(20);
System.out.println("Character at 0 index is: " + ch1);
System.out.println("Character at 5th index is: " + ch2);
System.out.println("Character at 11th index is: " + ch3);
System.out.println("Character at 20th index is: " + ch4);
```
Output:
```
Character at 0 index is: W
Character at 5th index is: m
Character at 11th index is: s
Character at 20th index is: n
```
**Example 2:** Throws _IndexOutOfBoundsException_ - if the index argument is negative or not less than the length of this string.
```java
String str = "Java Guides";
char ch1 = str.charAt(str.length() + 1);
System.out.println("character :: " + ch1);
```
Output:
```
Exception in thread "main" java.lang.StringIndexOutOfBoundsException: String index out of range: 12
	at java.lang.String.charAt(String.java:658)
	at com.javaguides.strings.methods.ChatAtExample.charAtExample2(ChatAtExample.java:26)
	at com.javaguides.strings.methods.ChatAtExample.main(ChatAtExample.java:6)
```
**Example 3:** How to get first and last character of the string
```java
String str = "Java Guides";
int strLength = str.length();
// Fetching first character
System.out.println("Character at 0 index is: " + str.charAt(0));
// The last Character is present at the string length-1 index
System.out.println("Character at last index is: " + str.charAt(strLength - 1));
```
Output;
```
Character at 0 index is: J
Character at last index is: s
```
### codePointAt(int index)
This method returns the character (Unicode code point) at the specified index. The index refers to char values (Unicode code units) and ranges from 0 to length()- 1.

This method throws the _IndexOutOfBoundsException_ - if the index argument is negative or not less than the length of this string.

Example:
```java
public class CodePointAtExample {
	public static void main(String[] args) {
		String str = "javaguides";
		int unicode = str.codePointAt(0);
		System.out.println("the character (Unicode code point) at the specified index is :: " + unicode);
	}
}
```
Output;
```
the character (Unicode code point) at the specified index is :: 106
```
### codePointBefore(int index)
This method returns the character (Unicode code point) before the specified index. The index refers to char values (Unicode code units) and ranges from 1 to length. 

This method throws the _IndexOutOfBoundsException_ - if the index argument is negative or not less than the length of this string.

Example:
```java
public class CodePointBeforeExample {
	public static void main(String[] args) {
		String str = "javaguides";
		int unicode = str.codePointBefore(1);
		System.out.println("the character (Unicode code point)"
				+ "  at the before specified index is :: " + unicode);
	}
}
```
Output:
```
the character (Unicode code point) at the before specified index is :: 106
```

This method returns the number of Unicode code points in the specified text range of this String. The text range begins at the specified beginIndex and extends to the char at index endIndex - 1. 

This method throws _IndexOutOfBoundsException_ - if the beginIndex is negative, or endIndex is larger than the length of this String, or beginIndex is larger than endIndex.

Example:
```java
public class CodePointCountExample {
	public static void main(String[] args) {
		String str = "javaguides";
		System.out.println("length of the string :: " + str.length());
		int unicode = str.codePointCount(0, str.length());
		System.out.println("the character (Unicode code point) "
				+ " at the specified index is :: " + unicode);
	}
}
```
Output:
```
length of the string :: 10
the character (Unicode code point)  at the specified index is :: 10
```
### compareTo(String anotherString)
Often, it is not enough to simply know whether two strings are identical. For sorting applications, you need to know which is less than, equal to, or greater than the next. A string is less than another if it comes before the other in dictionary order. A string is greater than another if it comes after the other in dictionary order. The method compareTo( ) serves
this purpose. It is specified by the Comparable<T> interface, which String implements. It has this general form:
```java
int compareTo(String str)
```
Here, str is the String being compared with the invoking String. The result of the  comparison is returned as values meaning:
* Less than zero The invoking string is less than str.
* Greater than zero The invoking string is greater than str.
* Zero The two strings are equal.
Example 1: Here is a sample program that sorts an array of strings. The program uses _compareTo( )_ to determine sort ordering for a bubble sort:
```
// A bubble sort for Strings.
public class CompareToSecondExample {
	static String arr[] = { "Now", "is", "the", "time", 
			"for", "all", "good", "men", "to", "come", "to", "the", "aid",
			"of", "their", "country" };

	public static void main(String args[]) {
		for (int j = 0; j < arr.length; j++) {
			for (int i = j + 1; i < arr.length; i++) {
				if (arr[i].compareTo(arr[j]) < 0) {
					String t = arr[j];
					arr[j] = arr[i];
					arr[i] = t;
				}
			}
			System.out.println(arr[j]);
		}
	}
}
```
The output of this program is the list of words:
```
Now
aid
all
come
country
for
good
is
men
of
the
the
their
time
to
to
```
As you can see from the output of this example, compareTo( ) takes into account uppercase and lowercase letters. The word "Now" came out before all the others because it begins with an uppercase letter, which means it has a lower value in the ASCII character set.

Example 2: compareTo method return different values example
```java
String s1 = "Hello World";
String s2 = "Hello World";
String s3 = "Java";
String s4 = "Guides";
System.out.println(s1.compareTo(s2));// 0 because both are equal
System.out.println(s1.compareTo(s3));// -2 because "H" is 2 times lower than "J"
System.out.println(s1.compareTo(s4));// 1 because "G" is 1 times greater than "H"
```
Output:
```
0
-2
1
```
Example 3: Compare string with black or empty string using compareTo() method.
Note that compare with empty string, returns length of the string.
```java
String s1 = "hello";
String s2 = "";
String s3 = "me";

// compare with empty string, returns length of the string
System.out.println(s1.compareTo(s2));

// If first string is empty, result would be negative
System.out.println(s2.compareTo(s3));
```
Output:
```
5
-2
```
### compareToIgnoreCase(String str)
Compares two strings lexicographically, ignoring case differences. This method returns an integer whose sign is that of calling compareTo with normalized versions of the strings where case differences have been eliminated by calling Character.toLowerCase(Character.toUpperCase(character)) on each character.

Example: 
```java
String s1="Hello World";  
String s2="hello world";  
String s3="Java";  
String s4="java";  
System.out.println(s1.compareToIgnoreCase(s2));
System.out.println(s3.compareToIgnoreCase(s4));  
```
Output:
```
0
0
```
This method returns a negative integer, zero, or a positive integer as the specified String is greater than, equal to, or less than this String, ignoring case considerations.

### concat(String str)

Concatenates the specified string to the end of this string. 

This method creates a new object that contains the invoking string with the contents of str appended to the end. _concat( )_ performs the same function as +.

Example:
```java
public class ConcatExmaple {
	public static void main(String[] args) {
		String str = "javaguides";
		str = str.concat(".net");
		System.out.println("Concatenates the specified string to the end of this string : " + str);
		
		System.out.println("cares".concat("s"));
		System.out.println("to".concat("get"));
	}
}
```
Output:
```
Concatenates the specified string to the end of this string : javaguides.net
caress
toget
```
### contains(CharSequence s)
Returns true if and only if this string contains the specified sequence of char values.

Example:
```java
public class ContainsExample {
	public static void main(String[] args) {
		String str = "javaguides";
		boolean contains = str.contains("guides");
		System.out.println("Contains : " + contains);
	}
}
```
Output:
```
Contains : true
```
### contentEquals()
There are two versions of contentEquals methods;

1. contentEquals(CharSequence cs) - Compares this string to the specified CharSequence.
2. contentEquals(StringBuffer sb) - Compares this string to the specified StringBuffer.

Example:

```java
public class ContentEqualsExample {
	public static void main(String[] args) {
		String str = "javaguides";
		String subStr = "javaguides";
		
		boolean isContentEquals = str.contentEquals(subStr);
		System.out.println("isContentEquals :: " + isContentEquals);
		
		isContentEquals = str.contentEquals(new StringBuffer(subStr));
		
		System.out.println("isContentEquals :: " + isContentEquals);
	}
}
```
Output:
```
isContentEquals :: true
isContentEquals :: true
```

### endsWith(String suffix)

This method tests if this string ends with the specified suffix. Returns true if the character sequence represented by the argument is a suffix of the character sequence represented by this object; false otherwise.

Example:
```java
public class EndsWithExample {
	public static void main(String[] args) {
		String str = "javaguides";
		String subStr = "guides";
		boolean endsWith = str.endsWith(subStr);
		System.out.println(str + " endsWith " + subStr +"  :: " + endsWith);
	}
}
```
Output:
```
javaguides endsWith guides  :: true
```
### equals(Object anObject) and equalsIgnoreCase(String anotherString)

To compare two strings for equality, use equals( ). It has this general form:
```java
boolean equals(Object str)
```
Here, str is the String object being compared with the invoking String object. It returns true if the strings contain the same characters in the same order, and false otherwise. The comparison is case-sensitive.

To perform a comparison that ignores case differences, call equalsIgnoreCase( ). When it compares two strings, it considers A-Z to be the same as a-z. It has this general form:
```java
boolean equalsIgnoreCase(String str)
```
Here, str is the String object being compared with the invoking String object. It, too, returns true if the strings contain the same characters in the same order, and false otherwise.

Here is an example that demonstrates equals( ) and equalsIgnoreCase( ):
```java
// Demonstrate equals() and equalsIgnoreCase().
class equalsDemo {
	public static void main(String args[]) {
		String s1 = "Hello";
		String s2 = "Hello";
		String s3 = "Good-bye";
		String s4 = "HELLO";
		System.out.println(s1 + " equals " + s2 + " -> " + s1.equals(s2));
		System.out.println(s1 + " equals " + s3 + " -> " + s1.equals(s3));
		System.out.println(s1 + " equals " + s4 + " -> " + s1.equals(s4));
		System.out.println(s1 + " equalsIgnoreCase " + s4 + " -> " + s1.equalsIgnoreCase(s4));
	}
}
```
The output from the program is shown here:
```
Hello equals Hello -> true
Hello equals Good-bye -> false
Hello equals HELLO -> false
Hello equalsIgnoreCase HELLO -> true
```
Example 2:
```java
public class EqualsExample {
	public static void main(String[] args) {
		String str = "javaguides";
		String str1 = "javaguides";
		String str3 = "javatutorial";
		boolean equal = str.equals(str1);
		System.out.println(" Is both string are equal :: " + equal);
	}

}
```
Output:
```
 Is both string are equal :: true
```
Example 3:
```java
public class EqualsIgnoreCaseExample {
	public static void main(String[] args) {
		String str = "javaguides";
		boolean equal = str.equalsIgnoreCase("JAVAguides");
		System.out.println("Strings are equal :: "  + equal);
	}
}
```
Output:
```
Strings are equal :: true
```


