In this post, we will write a Java program to checks if the String contains only Unicode letters or digits.

## Program explanation

* This program uses _Character.isLetterOrDigit(cs.charAt(i)_ method to check if the character is letter or digit.
* _testIsAlphanumeric()_ JUnit test case for testing this program.

## Java program to checks if the String contains only Unicode letters or digits
```java
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertTrue;

import org.junit.Test;

import com.javaguides.strings.StringUtility;

/**
 * Program to Checks if the CharSequence contains only Unicode letters or digits
 * @author GS-1787
 *
 */
public class IsAlphanumericExample {

	public static boolean isEmpty(final CharSequence cs) {
		return cs == null || cs.length() == 0;
	}
	
	public static boolean isAlphanumeric(final CharSequence cs) {
		if (isEmpty(cs)) {
			return false;
		}
		final int sz = cs.length();
		for (int i = 0; i < sz; i++) {
			if (!Character.isLetterOrDigit(cs.charAt(i))) {
				return false;
			}
		}
		return true;
	}
	
	@Test
	public void testIsAlphanumeric() {
		assertFalse(StringUtility.isAlphanumeric(null));
		assertFalse(StringUtility.isAlphanumeric(""));
		assertFalse(StringUtility.isAlphanumeric(" "));
		assertTrue(StringUtility.isAlphanumeric("a"));
		assertTrue(StringUtility.isAlphanumeric("A"));
		assertTrue(StringUtility.isAlphanumeric("kgKgKgKgkgkGkjkjlJlOKLgHdGdHgl"));
		assertFalse(StringUtility.isAlphanumeric("ham kso"));
		assertTrue(StringUtility.isAlphanumeric("1"));
		assertTrue(StringUtility.isAlphanumeric("hkHKHik6iUGHKJgU7tUJgKJGI87GIkug"));
		assertFalse(StringUtility.isAlphanumeric("_"));
		assertFalse(StringUtility.isAlphanumeric("hkHKHik*khbkuh"));
	}
}
```
