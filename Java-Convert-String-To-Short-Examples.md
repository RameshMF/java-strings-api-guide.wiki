In this article, we will show you how to convert Java String to Short code examples. There are different ways we can convert Java String to Short.

In this post, we will demonstrate converting String to Short in 4 ways.

## Java Convert String To Short Example
1. Convert using _Short.parseShort()_
1. Convert using _Short.valueOf()_
1. Convert using _new Short(String).shortValue()_
1. Convert using _DecimalFormat_

Refer the comments in below program are self descriptive.

```java
import java.text.DecimalFormat;
import java.text.ParseException;

/**
 * ConvertStringToShortExamples
 * @author javaguides.net
 *
 */
public class ConvertStringToShortExamples {
	public static void main(String[] args) {
		// Convert using Short.parseShort
		String numberAsString = "100";
		short number = Short.parseShort(numberAsString);
		System.out.println("Convert using Short.parseShort() : " + number);

		// Convert using Byte.valueOf()
		short number1 = Short.valueOf(numberAsString);
		System.out.println("Convert using Short.valueOf() : " + number1);

		// Convert using new Short(String).intValue()
		short number2 = new Short(numberAsString).shortValue();
		System.out.println("Convert using new Short(String).intValue() : " + number2);

		// Convert using DecimalFormat
		DecimalFormat decimalFormat = new DecimalFormat("#");
		try {
			short number3 = decimalFormat.parse(numberAsString).byteValue();
			System.out.println("Convert using DecimalFormat : " + number3);
		} catch (ParseException e) {
			System.out.println(numberAsString + " is not a valid number.");
		}
	}
}
```
Output:
```
Convert using Short.parseShort() : 100
Convert using Short.valueOf() : 100
Convert using new Short(String).intValue() : 100
Convert using DecimalFormat : 100
```