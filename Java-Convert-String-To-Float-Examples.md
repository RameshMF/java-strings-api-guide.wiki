In this article, we will show you how to convert Java String to Float code examples. There are different ways we can convert Java String to Float. This is a common scenario to convert String to Float in java programming language.

## Java Convert String To Float Example

In this example, we will demonstrate converting String to Float in 4 ways.

1. Convert using _Float.parseFloat()_
1. Convert using _Float.valueOf()_
1. Convert using _new Float(String).floatValue()_
1. Convert using _DecimalFormat_

Please refer the comments in below program are self descriptive.
```java
import java.text.DecimalFormat;
import java.text.ParseException;

/**
 * ConvertStringToFloatExamples
 * @author javaguides.net
 *
 */
public class ConvertStringToFloatExamples {
	public static void main(String[] args) {
		// Convert using Float.parseFloat()
		String numberAsString = "153.25f";
		float number = Float.parseFloat(numberAsString);
		System.out.println("The number is: " + number);
		
		//Convert using Double.valueOf()
		float number1 = Float.valueOf(numberAsString);
		System.out.println("The number is: " + number1);
		
		// Convert using new Double(String).doubleValue()
		Float floatObject = new Float(numberAsString);
		float number2 = floatObject.floatValue();
		System.out.println("The number is: " + number2);
		
		//Convert using DecimalFormat
		DecimalFormat decimalFormat = new DecimalFormat("#");
		try {
			float number3 = decimalFormat.parse(numberAsString).floatValue();
		   System.out.println("The number is: " + number3);
		} catch (ParseException e) {
		   System.out.println(numberAsString + " is not a valid number.");
		}
	}
}
```
Output:
```
Convert using Float.parseFloat() : 153.25
Convert using Double.valueOf() : 153.25
Convert using new Double(String).doubleValue() : 153.25
Convert using DecimalFormat : 153.25
```
