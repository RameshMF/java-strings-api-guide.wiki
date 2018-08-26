In this article, we will show you how to convert Java String to wrapper class Byte or primitive type _byte_. There are different ways we can convert Java String to Byte .

In this post, we will demonstrate converting String to Byte in 4 ways.

1. Convert using _Byte.parseByte()_
1. Convert using _Byte.valueOf()_
1. Convert using _new new Byte(String).byteValue()_
1. Convert using _DecimalFormat_

## Java Convert String To Byte Example
This program demonstrates how to convert Java String to wrapper class Byte or primitive type _byte_.
Refer the comments in below program are self-descriptive.

```java
import java.text.DecimalFormat;
import java.text.ParseException;

/**
 * ConvertStringToByteExamples
 * @author javaguides.net
 *
 */
public class ConvertStringToByteExamples {
	public static void main(String[] args) {
		// Convert using IByte.parseByte
		String numberAsString = "100";
		byte number = Byte.parseByte(numberAsString);
		System.out.println("Convert using Byte.parseByte() : " + number);

		// Convert using Byte.valueOf()
		byte number1 = Byte.valueOf(numberAsString);
		System.out.println("Convert using Byte.valueOf() : " + number1);

		// Convert using new Integer(String).intValue()
		byte number2 = new Byte(numberAsString).byteValue();
		System.out.println("Convert using new Byte(String).intValue() : " + number2);

		// Convert using DecimalFormat
		DecimalFormat decimalFormat = new DecimalFormat("#");
		try {
			byte number3 = decimalFormat.parse(numberAsString).byteValue();
			System.out.println("Convert using DecimalFormat : " + number3);
		} catch (ParseException e) {
			System.out.println(numberAsString + " is not a valid number.");
		}
	}
}
```
Output:
```
Convert using Byte.parseByte() : 100
Convert using Byte.valueOf() : 100
Convert using new Byte(String).intValue() : 100
Convert using DecimalFormat : 100
```
