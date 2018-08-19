In this article, we will show you how to convert Java String to Long code examples. There are different ways we can convert Java String to Long . This is common scenario to convert String to Long in java programming language.

In this post, we will demonstrate converting String to Long in 4 ways.
1. Convert using _Long.parseLong()_
1. Convert using _Long.valueOf()_
1. Convert using _new Long(String).longValue()_
1. Convert using _DecimalFormat_

## 1. Convert using Long.parseLong()

Long.parseLong() - Parses the string argument as a signed decimal long.
```java
//Convert using Long.parseLong()
String str = "123456";
long number = Long.parseLong(str);
System.out.println("Convert using Long.parseLong() :: " + number);
```
Output:
```
Convert using Long.parseLong() :: 123456
```

## 2. Convert using Long.valueOf()
```java
//Convert using Long.valueOf()
String str = "123456";
long number1 = Long.valueOf(str);
System.out.println("Convert using Long.valueOf() :: " + number1);
```
Output:
```
Convert using Long.valueOf() :: 123456
```

## 3. Convert using new Long(String).longValue()
```java
// Convert using new Long(String).longValue()
String str = "123456";
Long longObject = new Long(str);
long number2 = longObject.longValue();
System.out.println("Convert using new Long(String).longValue() :: " + number2);
```
Output:
```
Convert using new Long(String).longValue() :: 123456
```

## 4. Convert using DecimalFormat
```java
// Convert using DecimalFormat
String str = "123456";
DecimalFormat decimalFormat = new DecimalFormat("#");
try {
   long number3 = decimalFormat.parse(str).longValue();
   System.out.println("Convert using DecimalFormat: " + number3);
} catch (ParseException e) {
   System.out.println(str + " is not a valid number.");
}
```
Output:
```
Convert using DecimalFormat: 123456
```
## Complete Program for Reference
```java
import java.text.DecimalFormat;
import java.text.ParseException;

/**
 * ConvertStringToLongExamples
 * @author javaguides.net
 *
 */
public class ConvertStringToLongExamples {
	public static void main(String[] args) {
		
		//Convert using Long.parseLong()
		String str = "123456";
		long number = Long.parseLong(str);
		System.out.println("Convert using Long.parseLong() :: " + number);
		
		//Convert using Long.valueOf()
		long number1 = Long.valueOf(str);
		System.out.println("Convert using Long.valueOf() :: " + number1);
		
		// Convert using new Long(String).longValue()
		Long longObject = new Long(str);
		long number2 = longObject.longValue();
		System.out.println("Convert using new Long(String).longValue() :: " + number2);
		
		// Convert using DecimalFormat
		DecimalFormat decimalFormat = new DecimalFormat("#");
		try {
		   long number3 = decimalFormat.parse(str).longValue();
		   System.out.println("Convert using DecimalFormat: " + number3);
		} catch (ParseException e) {
		   System.out.println(str + " is not a valid number.");
		}
		
	}
}
```
Output:
```
Convert using Long.parseLong() :: 123456
Convert using Long.valueOf() :: 123456
Convert using new Long(String).longValue() :: 123456
Convert using DecimalFormat: 123456
```