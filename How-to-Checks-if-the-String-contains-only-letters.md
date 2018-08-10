In this post, we will write a Java program to Checks if the String contains only Unicode letters.

Program explaination
1. This program uses _Character.isLetter(cs.charAt(i)_ method to check if the character is letter or not.
2. testIsAlpha() JUnit test case for testing this program.

```java
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertTrue;

import org.junit.Test;

import com.javaguides.strings.StringUtility;

/**
 * Checks if the CharSequence contains only Unicode letters
 * @author javaguides.net
 *
 */
public class IsAlphaExample {
	
	public static boolean isAlpha(final CharSequence cs) {
		if (isEmpty(cs)) {
			return false;
		}
		final int sz = cs.length();
		for (int i = 0; i < sz; i++) {
			if (!Character.isLetter(cs.charAt(i))) {
				return false;
			}
		}
		return true;
	}
	
	public static boolean isEmpty(final CharSequence cs) {
		return cs == null || cs.length() == 0;
	}
	
	@Test
	public void testIsAlpha() {
		assertFalse(StringUtility.isAlpha(null));
		assertFalse(StringUtility.isAlpha(""));
		assertFalse(StringUtility.isAlpha(" "));
		assertTrue(StringUtility.isAlpha("a"));
		assertTrue(StringUtility.isAlpha("A"));
		assertTrue(StringUtility.isAlpha("kgKgKgKgkgkGkjkjlJlOKLgHdGdHgl"));
		assertFalse(StringUtility.isAlpha("ham kso"));
		assertFalse(StringUtility.isAlpha("1"));
		assertFalse(StringUtility.isAlpha("hkHKHik6iUGHKJgU7tUJgKJGI87GIkug"));
		assertFalse(StringUtility.isAlpha("_"));
		assertFalse(StringUtility.isAlpha("hkHKHik*khbkuh"));
	}
}
```