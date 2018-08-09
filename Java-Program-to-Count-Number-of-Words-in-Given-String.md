In this post, we will see simple Java program to count number of words in given string.

There are many ways to count numbers of words such as split the String results String Array and find we can find length of the String Array etc.

## Java Program to Count Number of Words in Given String
```java
package com.javaguides.strings.examples;

/**
 * Java Program to Count Number of Words in Given String
 * @author javaguides.net
 *
 */
public class CountNumberOfWordsInString {
	public static void main(String[] args) {
		method1();
		method2();
		method3();
	}

	private static void method1() {
		String str = "java developers guide";
		String[] strArray = str.split(" ");
		System.out.println("Number of words in a string = " + strArray.length);
	}

	private static void method2() {
		String str = "java developers guide";
		int count = 0;
		for (String word : str.split(" ")) {
			count++;
		}
		System.out.println("Number of words in a string = " + count);
	}

	private static void method3() {
		String str = "java developers guide";

		int count = 1;

		for (int i = 0; i < str.length() - 1; i++) {
			if ((str.charAt(i) == ' ') && (str.charAt(i + 1) != ' ')) {
				count++;

			}
		}
		System.out.println("Number of words in a string = " + count);
	}
}
```
Output:
```
Number of words in a string = 3
Number of words in a string = 3
Number of words in a string = 3
```
In above program, we have three ways to count number of words in given string.

Please write comments if you find anything incorrect, or you want to share more information about the topic discussed above.
