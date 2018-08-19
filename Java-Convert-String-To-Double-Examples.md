In this article, we will show you how to convert Java String to Double code examples. There are different ways we can convert Java String to Double. This is common scenario to convert String to Double in java programming language.

In this post, we will demonstrate converting String to Double in 4 ways.
1. Convert using _Double.parseDouble()_
1. Convert using _Double.valueOf()_
1. Convert using _new Double(String).doubleValue()_
1. Convert using _DecimalFormat_

## 1. Convert using Double.parseDouble()
_Double.parseDouble()_ - Returns a new double initialized to the value represented by the specified String, as performed by the valueOf method of class Double.
```java
// Convert using Double.parseDouble()
String str = "153.25";
double number = Double.parseDouble(str);
System.out.println("The number is: " + number);
```
Output:
```
The number is: 153.25
```
## 1. Convert using Double.valueOf()
```java
//Convert using Double.valueOf()
String str = "153.25";
double number1 = Double.valueOf(str);
System.out.println("The number is: " + number1);
```
Output:
```
The number is: 153.25
```
## 1. Convert using new Double(String).doubleValue()
```java
// Convert using new Double(String).doubleValue()
String str = "153.25";
Double doubleObject = new Double(str);
double number2 = doubleObject.doubleValue();
System.out.println("The number is: " + number2);
```
Output:
```
The number is: 153.25
```
## 1. Convert using DecimalFormat
```java
//Convert using DecimalFormat
String str = "153.25";
DecimalFormat decimalFormat = new DecimalFormat("#");
try {
   double number3 = decimalFormat.parse(str).doubleValue();
   System.out.println("The number is: " + number3);
} catch (ParseException e) {
   System.out.println(str + " is not a valid number.");
}
```
Output:
```
The number is: 153.25
```
## Complete Program for Reference
```java
import java.text.DecimalFormat;
import java.text.ParseException;

/**
 * ConvertStringToDoupleExamples
 * @author javaguides.net
 *
 */
public class ConvertStringToDoupleExamples {
	public static void main(String[] args) {
		// Convert using Double.parseDouble()
		String str = "153.25";
		double number = Double.parseDouble(str);
		System.out.println("The number is: " + number);
		
		//Convert using Double.valueOf()
		double number1 = Double.valueOf(str);
		System.out.println("The number is: " + number1);
		
		// Convert using new Double(String).doubleValue()
		Double doubleObject = new Double(str);
		double number2 = doubleObject.doubleValue();
		System.out.println("The number is: " + number2);
		
		//Convert using DecimalFormat
		DecimalFormat decimalFormat = new DecimalFormat("#");
		try {
		   double number3 = decimalFormat.parse(str).doubleValue();
		   System.out.println("The number is: " + number3);
		} catch (ParseException e) {
		   System.out.println(str + " is not a valid number.");
		}
	}
}
```
Output:
```
The number is: 153.25
The number is: 153.25
The number is: 153.25
The number is: 153.25
```