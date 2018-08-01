* Java StringBuffer class is used to create mutable (modifiable) string. The StringBuffer class in java is same as String class except it is mutable i.e. it can be changed.

* Java StringBuffer class is thread-safe i.e. multiple threads cannot access it simultaneously. So it is safe and will result in an order.

* StringBuffer may have characters and substrings inserted in the middle or appended to the end. StringBuffer will  utomatically grow to make room for such additions and often has more characters preallocated than are actually needed, to
* allow room for growth.

* The principal operations on a StringBuffer are the _append_ and _insert_ methods, which are overloaded so as to accept data of any type. Each effectively converts a given datum to a string and then appends or inserts the characters of that string to the string buffer. The append method always adds these characters at the end of the buffer; the insert method adds the characters at a specified point.

* StringBuffer Implemented Interfaces - Serializable, Appendable, CharSequence

## StringBuffer Constructors
StringBuffer defines these four constructors:
* StringBuffer( )
* StringBuffer(int size)
* StringBuffer(String str)
* StringBuffer(CharSequence chars)

### StringBuffer()
Constructs a string buffer with no characters in it and an initial capacity of 16 characters.
Example:
```java
StringBuffer buffer = new StringBuffer();
System.out.println(buffer.capacity());
```
Output:
```
16
```

### StringBuffer(int capacity)

Constructs a string buffer with no characters in it and the specified initial capacity.
The parameters capacity the initial capacity. This method throws _NegativeArraySizeException_ - if the capacity argument is less than 0.

Example:
```
StringBuffer buffer4 = new StringBuffer(20);
System.out.println(buffer4.capacity());
```
Output:
```
20
```

### StringBuffer(String str)

Constructs a string buffer initialized to the contents of the specified string. The initial capacity of the string buffer is 16 plus the length of the string argument.
the parameter _str_ the initial contents of the buffer.
Example:
```java
StringBuffer buffer2 = new StringBuffer("javaguides");
System.out.println(buffer2.capacity());
```
Output:
```
26
```
Note that the capacity in above example, it gives String length plus initial capacity.

### StringBuffer(CharSequence seq)

Constructs a string buffer that contains the same characters as the specified CharSequence. The initial capacity of the string buffer is 16 plus the length of the CharSequence argument. 

If the length of the specified CharSequence is less than or equal to zero, then an empty buffer of capacity 16 is returned.

Example:
```java
CharSequence charSequence = new StringBuilder("charSequence");
StringBuffer buffer3 = new StringBuffer(charSequence);
System.out.println(buffer3);
```
Output:
```
charSequence
```
### append() methods
It has several overloaded versions. Here are a all of its forms:

1. _StringBuffer append(boolean b)_ - Appends the string representation of the boolean argument to the sequence.
1. _StringBuffer append(char c)_ - Appends the string representation of the char argument to this sequence.
1. _StringBuffer append(char[] str)_ - Appends the string representation of the char array argument to this sequence.
1. _StringBuffer append(char[] str, int offset, int len)_ - Appends the string representation of a subarray of the char array argument to this sequence.
1. _StringBuffer append(CharSequence s)_ - Appends the specified CharSequence to this sequence.
1. _StringBuffer append(CharSequence s, int start, int end)_ - Appends a subsequence of the specified CharSequence to this sequence.
1. _StringBuffer append(double d)_ - Appends the string representation of the double argument to this sequence.
1. _StringBuffer append(float f)_ - Appends the string representation of the float argument to this sequence.
1. _StringBuffer append(int i)_ - Appends the string representation of the int argument to this sequence.
1. _StringBuffer append(long lng)_ - Appends the string representation of the long argument to this sequence.
1. _StringBuffer append(Object obj)_ - Appends the string representation of the Object argument.
1. _StringBuffer append(String str)_ - Appends the specified string to this character sequence.
1. _StringBuffer append(StringBuffer sb)_ - Appends the specified StringBuffer to this sequence.
1. _StringBuffer appendCodePoint(int codePoint)_ - Appends the string representation of the codePoint argument to this sequence.

Let's demonstrate each append() method with examples.

Example: This program demonstrate the usage of above 14 append methods.
```java
public class AppendExample {
	public static void main(String[] args) {
		// 14 append overloaded methods

		// Append String
		StringBuffer buffer;
		buffer = new StringBuffer().append("guides");
		System.out.println("Append String : " + buffer);

		// Append char
		buffer = new StringBuffer().append('c');
		System.out.println("Append char : " + buffer);

		// Append Object
		buffer = new StringBuffer().append(new Object().getClass());
		System.out.println("Append Object : " + buffer);

		// Append chars
		char[] chars = { 'j', 'a', 'v', 'a' };
		buffer = new StringBuffer().append(chars);
		System.out.println("Append chars : " + buffer);

		// Append charSequence
		CharSequence charSequence = new String("charSequence");
		buffer = new StringBuffer().append(charSequence);
		System.out.println("Append charSequence : " + buffer);

		// Append Double
		buffer = new StringBuffer().append(10.0d);
		System.out.println("Append Double : " + buffer);

		// Append Float
		buffer = new StringBuffer().append(10.5f);
		System.out.println("Append Float : " + buffer);

		// Append int
		buffer = new StringBuffer().append(100);
		System.out.println("Append int : " + buffer);

		// Append Boolean
		buffer = new StringBuffer().append(true);
		System.out.println("Append Boolean : " + buffer);

		// Append Long
		buffer = new StringBuffer().append(1000);
		System.out.println("Append Long : " + buffer);

		// Append stringbuffer
		buffer = new StringBuffer().append(new StringBuffer("stringbuffer"));
		System.out.println("Append stringbuffer : " + buffer);

		// Appends the string representation of a subarray of the char array
		// argument to this sequence.
		buffer = new StringBuffer().append(chars, 1, 3);
		System.out.println("Appends the string representation of a "
				+ " subarray of the char array argument to this sequence.  : " + buffer);

		// Appends a subsequence of the specified CharSequence to this sequence
		buffer = new StringBuffer().append("javaguides", 0, 9);
		System.out.println("Appends a subsequence of the specified " 
		+ " CharSequence to this sequence. : " + buffer);

		// Appends the string representation of the codePoint argument to this
		// sequence.
		buffer = new StringBuffer().appendCodePoint(5);
		System.out.println(
				"Appends the string representation of the "
		+ " codePoint argument to this sequence.  : " + buffer);
	}
}
```
Output:
```
Append String : guides
Append char : c
Append Object : class java.lang.Object
Append chars : java
Append charSequence : charSequence
Append Double : 10.0
Append Float : 10.5
Append int : 100
Append Boolean : true
Append Long : 1000
Append stringbuffer : stringbuffer
Appends the string representation of a  subarray of the char array argument to this sequence.  : ava
Appends a subsequence of the specified  CharSequence to this sequence. : javaguide
Appends the string representation of the  codePoint argument to this sequence.  : 
```

### int java.lang.StringBuffer.capacity()

This method returns the current capacity. The capacity is the amount of storage available for newly inserted characters, beyond which an allocation will occur.

Example: This simple program demonstrate the usage of _capacity()_ method.
```java
public class CapacityExample {
	public static void main(String[] args) {
		StringBuffer builder = new StringBuffer("javaguides");
		int capacity = builder.capacity();
		
		// inital capacity
		System.out.println(new StringBuffer().capacity());
		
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

### char java.lang.StringBuffer.charAt(int index)

Returns the char value at the specified index. An index ranges from zero to length() - 1. The first char value of the sequence is at index zero, the next at index one, and so on, as for array indexing. 

To extract a single character from a _String_, you can refer directly to an individual character via the _charAt( )_ method.

**Example 1:** Returns the char value at the specified index of this string. The first char value is at index 0.
```java