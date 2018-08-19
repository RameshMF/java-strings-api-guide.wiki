In this article, we will show you how to convert Java String to Integer code examples. There are different ways we can convert Java String to Integer. This is common scenario to convert String to Integer in java programming language.

In this post, we will demonstrate converting String to Integer in 4 ways.
1. Convert using _Integer.parseInt()_
1. Convert using _Integer.valueOf()_
1. Convert using _new Integer(String).intValue()_
1. Convert using _DecimalFormat_

## 1. Convert using Integer.parseInt()
_Integer.parseInt()_ - Parses the string argument as a signed decimal integer.
```java
// Convert using Integer.parseInt()
String str = "1234";
int number = Integer.parseInt(str);
System.out.println("Convert using Integer.parseInt() : " + number);
```
Output:
```
Convert using Integer.parseInt() : 1234
```

## 2. Convert using Integer.valueOf()
The Integer.valueOf() static method will return an Integer object holding the value of the specified String.
```java
// Convert using Integer.valueOf()
String str = "1234";
int number1 = Integer.valueOf(str);
System.out.println("Convert using Integer.valueOf() : " + number1);
```
Output:
```
Convert using Integer.valueOf() : 1234
```
## 3. Convert using new Integer(String).intValue()
Another alternative method is to create an instance of Integer class and then invoke it's intValue() method.
```java
// Convert using new Integer(String).intValue()
String str = "1234";
int number2 = new Integer(str).intValue();
System.out.println("Convert using new Integer(String).intValue() : " + number2);
```
Output:
```
Convert using new Integer(String).intValue() : 1234
```
## 4. Convert using DecimalFormat
The class java.text.DecimalFormat is a class that can be used to convert a number to it's String representation. It can also be used the other way around - it can parse a String into it's numerical representation.
```java
// Convert using DecimalFormat
String str = "1234";
DecimalFormat decimalFormat = new DecimalFormat("#");
try {
	int number3 = decimalFormat.parse(str).intValue();
	System.out.println("Convert using DecimalFormat : " + number3);
} catch (ParseException e) {
	System.out.println(str + " is not a valid number.");
}
```
Output:
```
Convert using DecimalFormat : 1234
```
## Complete Program for Reference
```java
import java.text.DecimalFormat;
import java.text.ParseException;

/**
 * ConvertStringToIntegerExamples
 * @author javaguides.net
 *
 */
public class ConvertStringToIntegerExamples {
	public static void main(String[] args) {
		// Convert using Integer.parseInt()
		String str = "1234";
		int number = Integer.parseInt(str);
		System.out.println("Convert using Integer.parseInt() : " + number);

		// Convert using Integer.valueOf()
		int number1 = Integer.valueOf(str);
		System.out.println("Convert using Integer.valueOf() : " + number1);

		// Convert using new Integer(String).intValue()
		int number2 = new Integer(str).intValue();
		System.out.println("Convert using new Integer(String).intValue() : " + number2);

		// Convert using DecimalFormat
		DecimalFormat decimalFormat = new DecimalFormat("#");
		try {
			int number3 = decimalFormat.parse(str).intValue();
			System.out.println("Convert using DecimalFormat : " + number3);
		} catch (ParseException e) {
			System.out.println(str + " is not a valid number.");
		}
	}
}
```
Output:
```
Convert using Integer.parseInt() : 1234
Convert using Integer.valueOf() : 1234
Convert using new Integer(String).intValue() : 1234
Convert using DecimalFormat : 1234
```