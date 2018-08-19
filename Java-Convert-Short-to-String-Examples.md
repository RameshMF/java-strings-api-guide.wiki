In this article, we will show you how to convert Java Boolean to String code examples. There are different ways we can convert Java Boolean to String.

In this example, we will demonstrate converting Boolean to String in 2 ways.

1. Convert using _String.valueOf(s)_
1. Convert using _Short.toString(s)_

```java
/**
 * Class to Convert Short To String Example
 * @author javaguides.net
 *
 */

public class ConvertShortToStringExample {
	public static void main(String[] args) {

		/*
		 * Method 1: using valueOf() method of String class.
		 */
		short s = 10;
		String shortStr = String.valueOf(s);
		System.out.println("Convert short to string using valueOf method ::" + shortStr);

		/*
		 * Method 2: using toString() method of Short class
		 */
		String shortStr1 = Short.toString(s);
		System.out.println("Convert short to string using Short.toString method ::" + shortStr1);
	}
}
```
Output:
```
Convert short to string using valueOf method ::10
Convert short to string using Short.toString method ::10
```