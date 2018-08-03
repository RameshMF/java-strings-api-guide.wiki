* Java StringBuilder class is used to create mutable (modifiable) string. The Java StringBuilder class is same as StringBuffer class except that it is non-synchronized. It is available since JDK 1.5. 

* A mutable sequence of characters. This class provides an API compatible with StringBuffer, but with no guarantee of synchronization. This class is designed for use as a drop-in replacement for StringBuffer in places where the string buffer was being used by a single thread (as is generally the case). 

* Where possible, it is recommended that this class be used in preference to StringBuffer as it will be faster under most implementations. 

* The principal operations on a StringBuilder are the _append_ and _insert_ methods, which are overloaded so as to accept data of any type. Each effectively converts a given datum to a string and then appends or inserts the characters of that string to the string builder. The append method always adds these characters at the end of the builder; the insert method adds the characters at a specified point. 

* As we know iInstances of StringBuilder are not safe for use by multiple threads. If such synchronization is required then it is recommended that java.lang.StringBuffer be used. 

## StringBuilder Constructors
StringBuilder defines these four constructors:
* StringBuilder()
* StringBuilder(String str)
* StringBuilder(int capacity)
* StringBuilder(CharSequence seq)

### StringBuilder()
Constructs a string builder with no characters in it and an initial capacity of 16 characters.
```java
StringBuilder builder = new StringBuilder();
System.out.println(builder.capacity());
```
Output:
```
16
```

### StringBuilder(String str)

Constructs a string builder initialized to the contents of the specified string. The initial capacity of the string builder is 16 plus the length of the string argument.

**Parameters:**str the initial contents of the buffer.

Example:
```java
StringBuilder builder2 = new StringBuilder("javaguides");
System.out.println(builder2.capacity());
```
Output:
```
26
```

### StringBuilder(int capacity)

Constructs a string builder with no characters in it and an initial capacity specified by the capacity argument.

**Parameters:**capacity the initial capacity.

Throws:NegativeArraySizeException - if the capacity argument is less than 0.

Example:
```java
StringBuilder builder4 = new StringBuilder(10);
System.out.println(builder4.capacity());
```
Output:
```
10
```

### StringBuilder(CharSequence seq)
Constructs a string builder that contains the same characters as the specified CharSequence. The initial capacity of the string builder is 16 plus the length of the CharSequence argument.

**Parameters:**seq the sequence to copy.

Example:
```java
CharSequence charSequence = new String("charSequence");
StringBuilder builder3 = new StringBuilder(charSequence);
System.out.println(builder3.capacity());
```
Output:
```
28
```
## StringBuilder APIs/Methods

### append() methods
It has several overloaded versions. Here are a all of its forms:

1. _StringBuilder append(boolean b)_ - Appends the string representation of the boolean argument to the sequence.
1. _StringBuilder append(char c)_ - Appends the string representation of the char argument to this sequence.
1. _StringBuilder append(char[] str)_ - Appends the string representation of the char array argument to this sequence.
1. _StringBuilder append(char[] str, int offset, int len)_ - Appends the string representation of a subarray of the char array argument to this sequence.
1. _StringBuilder append(CharSequence s)_ - Appends the specified CharSequence to this sequence.
1. _StringBuilder append(CharSequence s, int start, int end)_ - Appends a subsequence of the specified CharSequence to this sequence.
1. _StringBuilder append(double d)_ - Appends the string representation of the double argument to this sequence.
1. _StringBuilder append(float f)_ - Appends the string representation of the float argument to this sequence.
1. _StringBuilder append(int i)_ - Appends the string representation of the int argument to this sequence.
1. _StringBuilder append(long lng)_ - Appends the string representation of the long argument to this sequence.
1. _StringBuilder append(Object obj)_ - Appends the string representation of the Object argument.
1. _StringBuilder append(String str)_ - Appends the specified string to this character sequence.
1. _StringBuilder append(StringBuffer sb)_ - Appends the specified StringBuffer to this sequence.
1. _StringBuilder appendCodePoint(int codePoint)_ - Appends the string representation of the codePoint argument to this sequence.

Let's demonstrate each append() method with examples.

Example: This program demonstrate the usage of above 14 append methods.
```java
public class AppendExample {
	public static void main(String[] args) {
		// 13 append overloaded methods

		StringBuilder builder;
		// append String

		// Append String
		builder = new StringBuilder().append("guides");
		System.out.println("Append string : " + builder);
		
		// Append char
		builder = new StringBuilder().append('c');
		System.out.println("Append char : " + builder);
		// Append Object
		builder = new StringBuilder().append(new Object().getClass());
		System.out.println("Append Object : " + builder);
		
		// Append chars
		char[] chars = { 'j', 'a', 'v', 'a' };
		builder = new StringBuilder().append(chars);
		System.out.println("Append chars : " + builder);
		
		// Append charSequence
		builder = new StringBuilder().append("charSequence");
		System.out.println("Append charSequence : " + builder);
		
		// Append Double
		builder = new StringBuilder().append(10.0d);
		System.out.println("Append Double : " + builder);
		
		// Append Float
		builder = new StringBuilder().append(10.5f);
		System.out.println("Append Float : " + builder);
		
		// Append int
		builder = new StringBuilder().append(100);
		System.out.println("Append int : " + builder);
		
		// Append Boolean
		builder = new StringBuilder().append(true);
		System.out.println("Append Boolean : " + builder);
		
		// Append Long
		builder = new StringBuilder().append(100000);
		System.out.println("Append Long : " + builder);
		
		// Appends the specified StringBuffer to this sequence
		builder = new StringBuilder().append(new StringBuffer("stringbuffer"));
		System.out.println("Append StringBuffer : " + builder);
		
		// Appends the string representation of a subarray of the char array.
		builder = new StringBuilder().append(chars, 1, 3);
		System.out.println("Append subarray of the char array : " + builder);
		
		// Appends a subsequence of the specified CharSequence to this sequence.
		builder = new StringBuilder().append("javaguides", 0, 9);
		System.out.println("Append CharSequence : " + builder);
		
		// Appends the string representation of the codePoint argument to this
		// sequence.
		builder = new StringBuilder("javaguides").appendCodePoint(0);
		System.out.println("Append appendCodePoint : " + builder);

	}
}
```
Output:
```
Append string : guides
Append char : c
Append Object : class java.lang.Object
Append chars : java
Append charSequence : charSequence
Append Double : 10.0
Append Float : 10.5
Append int : 100
Append Boolean : true
Append Long : 100000
Append StringBuffer : stringbuffer
Append subarray of the char array : ava
Append CharSequence : javaguide
Append appendCodePoint : javaguides
```

### int java.lang.StringBuilder.capacity()

This method returns the current capacity. The capacity is the amount of storage available for newly inserted characters, beyond which an allocation will occur.

Example: This simple program demonstrate the usage of _capacity()_ method.
```java
public class CapacityExample {
	public static void main(String[] args) {
		StringBuilderbuilder = new StringBuilder("javaguides");
		int capacity = builder.capacity();
		
		// inital capacity
		System.out.println(new StringBuilder().capacity());
		
		// intial capacity 16 + number of characters in string
		System.out.println("Capacity of the string :: " + capacity);
	}
}
```
Output:
```
16
Capacity of the string :: 26
```
### char java.lang.StringBuilder.charAt(int index)

Returns the _char_ value at the specified index. An index ranges from zero to _length() - 1_. The first char value of the sequence is at index zero, the next at index one, and so on, as for array indexing. 

To extract a single character from a _String_, you can refer directly to an individual character via the _charAt( )_ method.

This method throws _IndexOutOfBoundsException_ - if index is negative or greater than or equal to length().

**Example 1:** Returns the char value at the specified index of this string. The first char value is at index 0.
```java
StringBuilder builder = new StringBuilder("Welcome to string handling guide");
char ch1 = builder.charAt(0);
char ch2 = builder.charAt(5);
char ch3 = builder.charAt(11);
char ch4 = builder.charAt(20);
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

Example 2: Example how to get first and last character of the string
```java
public static void charAtExample2() {
StringBuilder builder = new StringBuilder("Java Guides");
int strLength = builder .length() - 1;
// Fetching first character
System.out.println("Character at 0 index is: " + builder .charAt(0));
// The last Character is present at the string length-1 index
System.out.println("Character at last index is: " + builder .charAt(strLength));
```
Output:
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
		StringBuilder builder = new StringBuilder("javaguides");
		int unicode = builder.codePointAt(0);
		System.out.println("the character (Unicode code point) at the specified index is :: " + unicode);
	}
}
```
Output;
```
the character (Unicode code point) at the specified index is :: 106
```

### int java.lang.AbstractStringBuilder.codePointBefore(int index)

Returns the character (Unicode code point) before the specified index. The index refers to char values (Unicode code units) and ranges from 1 to length().

Example: 
```java
public class CodePointBeforeExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		int unicode = builder.codePointBefore(1);
		System.out.println("the character (Unicode code point) at the before specified index is :: " + unicode);
	}
}
```
Output:
```
the character (Unicode code point) at the before specified index is :: 106
```
### codePointCount(int beginIndex, int endIndex)
This method returns the number of Unicode code points in the specified text range of this String. The text range begins at the specified beginIndex and extends to the char at index endIndex - 1. 

This method throws _IndexOutOfBoundsException_ - if the beginIndex is negative, or endIndex is larger than the length of this String, or beginIndex is larger than endIndex.

Example:
```java
public class CodePointCountExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		System.out.println("length of the string :: " + builder.length());
		int unicode = builder.codePointCount(0, builder.length());
		System.out.println("the character (Unicode code point) at the specified index is :: " + unicode);
	}
}
```
Output:
```
length of the string :: 10
the character (Unicode code point) at the specified index is :: 10
```
### StringBuilder java.lang.StringBuilder.delete(int start, int end)

This method removes the characters in a substring of this sequence. The substring begins at the specified start and extends to the character at index end - 1 or to the end of the sequence if no such character exists. If start is equal to end, no changes are made.

Example: Example to delete substring 'java' from string 'javaguides' using delete() method.
```java
public class DeleteExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		
		// start with index and end with end -1
		StringBuilder subBuilder = buffer.delete(0, 4);
		System.out.println("Delete string 'java' from string 'javaguides' : " + subBuilder.toString());
	}
}
```
Output:
```
Delete string 'java' from string 'javaguides' : guides
```

### StringBuilder java.lang.StringBuilder.deleteCharAt(int index)

This method removes the char at the specified position in this sequence. This sequence is shortened by one char. 

This method throws _StringIndexOutOfBoundsException_ - if the index is negative or greater than or equal to length().

Example: Example to delete character 'g' from string 'javaguides' using deleteCharAt() method.
```
public class DeleteCharAtExample {
	public static void main(String[] args) {
		StringBuilder subBuilder = new StringBuilder("javaguides").deleteCharAt(4);
		System.out.println("Delete char 'g' from string 'javaguides' : " + subBuilder1);
	}
}
```
Output:
```
Delete char 'g' from string 'javaguides' : javauides
```
### void java.lang.StringBuilder.ensureCapacity(int minimumCapacity)

Ensures that the capacity is at least equal to the specified minimum. If the current capacity is less than the argument, then a new internal array is allocated with greater capacity. The new capacity is the larger of: 
* The minimumCapacity argument. 
* Twice the old capacity, plus 2.

Example: Example to ensure capacity of string buffer using ensureCapacity() method.
```java
public class EnsureCapacityExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder();
		builder.ensureCapacity(11);
	    System.out.println(builder.capacity());
	}
}
```
Output:
```
16
```
### void getChars(int srcBegin, int srcEnd, char[] dst, int dstBegin)
Characters are copied from this sequence into the destination character array dst.

Example:Example to copy characters from this sequence into the destination character array dst.
```java
public class GetCharsExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		char[] dst = new char[builder.length()];
		builder.getChars(0, builder.length(), dst, 0);
		
		for (char c : dst) {
			System.out.println(c);
		}
	}
}
```
Output:
```
j
a
v
a
g
u
i
d
e
s
```
### indexOf() methods
There two forms of indexOf() methods
* indexOf(String str) - Returns the index within this string of the first occurrence of the specified substring.
* indexOf(String str, int fromIndex) - Returns the index within this string of the first occurrence of the specified substring, starting at the specified index.

Example: This is simple program to demonstrate 2 _indexOf()_ methods with different signatures.
```java
public class IndexOfExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		
		// method 1
		int index = builder.indexOf("guides");
		System.out.println(index);
		
		// method2
		index = builder.indexOf("guides", 3);
		System.out.println(index);
	}
}
```
Output:
```
4
4
```
### insert() methods
insert() method has 12 overloaded versions. Here are a all of its forms:
1. _StringBuilder insert(int offset, boolean b)_ - Inserts the string representation of the boolean argument into this sequence.
1. _StringBuilder insert(int offset, char c)_ - Inserts the string representation of the char argument into this sequence.
1. _StringBuilder insert(int offset, char[] str)_ - Inserts the string representation of the char array argument into this sequence.
1. _StringBuilder insert(int index, char[] str, int offset, int len)_ - Inserts the string representation of a subarray of the str array argument into this sequence.
1. _StringBuilder insert(int dstOffset, CharSequence s)_ - Inserts the specified CharSequence into this sequence.
1. _StringBuilder insert(int dstOffset, CharSequence s, int start, int end)_ - Inserts a subsequence of the specified CharSequence into this sequence.
1. _StringBuilder insert(int offset, double d)_ - Inserts the string representation of the double argument into this sequence.
1. _StringBuilder insert(int offset, float f)_ - Inserts the string representation of the float argument into this sequence.
1. _StringBuilder insert(int offset, int i)_ - Inserts the string representation of the second int argument into this sequence.
1. _StringBuilder insert(int offset, long l)_ - Inserts the string representation of the long argument into this sequence.
1. _StringBuilder insert(int offset, Object obj)_ - Inserts the string representation of the Object argument into this character sequence.
1. _StringBuilder insert(int offset, String str)_ - Inserts the string into this character sequence.

Example: Below simple program demonstrate the usage of all insert() overloaded methods.
```java
public class InsertExample {
	public static void main(String[] args) {

		// 12 insert overloaded method
		StringBuilder builder = new StringBuilder("javaguides").insert(1, true);
		System.out.println(builder.toString());

		builder = new StringBuilder("javaguides").insert(0, 'J');
		System.out.println(builder.toString());

		char[] chars = { 'd', 'e', 'v', 'e', 'l', 'o', 'p', 'e', 'r' };
		builder = new StringBuilder("javaguides").insert(4, chars);
		System.out.println(builder.toString());

		CharSequence charSequence = new StringBuilder("J2EE/");
		builder = new StringBuilder("javaguides").insert(0, charSequence);
		System.out.println(builder.toString());

		builder = new StringBuilder("javaguides").insert(0, 100.0d);
		System.out.println(builder.toString());

		builder = new StringBuilder("javaguides").insert(0, 100.0f);
		System.out.println(builder.toString());

		builder = new StringBuilder("javaguides").insert(0, 100);
		System.out.println(builder.toString());

		builder = new StringBuilder("javaguides").insert(0, 100l);
		System.out.println(builder.toString());

		builder = new StringBuilder("javaguides").insert(0, new Object());
		System.out.println(builder.toString());

		builder = new StringBuilder("javaguides").insert(0, "ultimate");
		System.out.println(builder.toString());

		builder = new StringBuilder("javaguides").insert(0, chars, 0, chars.length);
		System.out.println(builder.toString());

		builder = new StringBuilder("javaguides").insert(0, charSequence, 0, charSequence.length());
		System.out.println(builder.toString());
	}
}
```
Output:
```
jtrueavaguides
Jjavaguides
javadeveloperguides
J2EE/javaguides
100.0javaguides
100.0javaguides
100javaguides
100javaguides
java.lang.Object@15db9742javaguides
ultimatejavaguides
developerjavaguides
J2EE/javaguides
```
### lastIndexOf() methods
lastIndexOf() method has 2 overloaded versions. Here are a all of its forms:
1. int lastIndexOf(String str) - Returns the index within this string of the rightmost occurrence of the specified substring.
1. int lastIndexOf(String str, int fromIndex) - Returns the index within this string of the last occurrence of the specified substring.

Example: This example demonstrate the usage of 2 lastIndexOf() overloaded methods.
```java
public class LastIndexOfExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");

		// method1
		int lastIndexOf = builder.lastIndexOf("guides");
		System.out.println(" last index of given string 'guides' in' "
		  + builder.toString() + "' ::  " + lastIndexOf);

		// method 2
		lastIndexOf = builder.lastIndexOf("java", 3);
		System.out.println(" last index of given string 'java' in' "
		   + builder.toString() + "' ::  " + lastIndexOf);
	}
}
```
Output:
```
 last index of given string 'guides' in' javaguides' ::  4
 last index of given string 'java' in' javaguides' ::  0
```
### int length()
Returns the length (character count).

Example:
```java
public class LengthExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		int length = builder.length();
		System.out.println(" length of the string '" + builder + "' is :: " + length);
	}
}
```
Output:
```
 length of the string 'javaguides' is :: 10
```
### StringBuilder java.lang.StringBuilder.replace(int start, int end, String str)

Replaces the characters in a substring of this sequence with characters in the specified String. The substring begins at the specified start and extends to the character at index end - 1 or to the end of the sequence if no such character exists. First the characters in the substring are removed and then the specified String is inserted at start. (This sequence will be lengthened to accommodate the specified String if necessary.)

Example: Example to replace string "ja" with string "java" using replace() method.
```java
public class ReplaceExample {
	public static void main(String[] args) {
		StringBuilder buffer = new StringBuilder("jaguides");
		
		// replace ja with java- start index 0 and end index -1
		StringBuilder subBuffer = buffer.replace(0, 2, "java");
		
		System.out.println(subBuffer);
	}
}
```
Output:
```
javaguides
```
### StringBuilder reverse()
Causes this character sequence to be replaced by the reverse of the sequence.

Example: Example to reverse the given String "javaguides" using reverse() method.
```java
public class ReverseExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		StringBuilder reverse = builder.reverse();
		System.out.println("Reversed string :" + reverse);
	}
}
```
Output:
```
Reversed string :sediugavaj
```
### void setCharAt(int index, char ch)
The character at the specified index is set to ch.

Example: Example to set character at index 0 with character 'J' using setCharAt() method.
```java
public class SetCharExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		builder.setCharAt(0, 'J');
		System.out.println(builder.toString());
	}
}
```
Output;
```
Javaguides
```
### void setLength(int newLength)
Sets the length of the character sequence.

Example: Example to reset the length of the StringBuilder using setLength() method.

```java
public class SetLengthExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		System.out.println("Before set length to 0 : " + builder.length());
		builder.setLength(0);
		System.out.println("After set length to 0 : " + builder.length());
	}
}
```
Output:
```
Before set length to 0 : 10
After set length to 0 : 0
```
### substring() methods
There are two overloaded versions of substring() method:
1. String	substring(int start) - Returns a new String that contains a subsequence of characters currently contained in this character sequence.
1. String	substring(int start, int end) - Returns a new String that contains a subsequence of characters currently contained in this sequence.

Example: This example demonstrate the usage of both  overloaded versions of substring() methods.
```java
public class SubStringExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		// substring from start to end
		String subStr = buffer.substring(0, builder.length());
		System.out.println("substring from 0 to length of the string : " + subStr);
		
		// print java
		System.out.println(builder.substring(0, 4));
		
		// print guides
		System.out.println(builder.substring(4, builder.length()));
	}
}
```
Output:
```
substring from 0 to length of the string : javaguides
java
guides
```
### String toString()
Returns a string representing the data in this sequence.

Example:
```java
public class ToStringExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides");
		System.out.println(builder.toString());
	}
}
```
Output:
```
javaguides
```
### void trimToSize()
Attempts to reduce storage used for the character sequence.

Example:
```java
public class TrimToSizeExample {
	public static void main(String[] args) {
		StringBuilder builder = new StringBuilder("javaguides ");
		System.out.println(builder.capacity());
		builder.trimToSize();
		System.out.println(builder.capacity());
	}
}
```
Output:
```
27
11
```

## Reference

https://docs.oracle.com/javase/8/docs/api/java/lang/StringBuilder.html