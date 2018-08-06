In this article, we will learn the useful String utility methods. You can use these String utility methods in your day to day project work. This post provides a list of 27 useful and commonly used String utility methods.

Utility methods perform common, often reused functions and they don't require to have object level state, that is they tend to be global functions.

As we know that Java provides built-in functions to handle String operations but there are few more things we do on a regular basis and can be reused. In this post, we will discuss about commonly used and may be helpful to keep handy as StringUtil class with static methods.

Note that the popular frameworks like Spring, Hibernate and Apache projects uses this kind of common String utility classes or methods as reusable methods.

## Empty checks methods

### 1. _isEmpty(CharSequence cs)_

Checks if a CharSequence is empty ("") or null.

```java
public static boolean isEmpty(final CharSequence cs) {
        return cs == null || cs.length() == 0;
}
```
JUnit test case for above method:
```java
@Test
public void isEmptyTest() {
	assertTrue(StringUtility.isEmpty(null));
	assertTrue(StringUtility.isEmpty(""));
	assertFalse(StringUtility.isEmpty(" "));
	assertFalse(StringUtility.isEmpty("bob"));
	assertFalse(StringUtility.isEmpty("  bob  "));
}
```
### 2. _isNotEmpty(final CharSequence cs)_
Checks if a CharSequence is not empty ("") and not null.

```java
public static boolean isNotEmpty(final CharSequence cs) {
	return !isEmpty(cs);
}

public static boolean isEmpty(final CharSequence cs) {
        return cs == null || cs.length() == 0;
}
```
Note that _isNotEmpty()_ internally made a call to isEmpty() method.

### 3. _isAnyEmpty(final CharSequence... css)_
Checks if any of the CharSequences are empty ("") or null.
```java
public static boolean isAnyEmpty(final CharSequence... css) {
	 if (css != null && css.length == 0) {
	return false;
  }
  for (final CharSequence cs : css){
	if (isEmpty(cs)) {
	  return true;
	}
  }
  return false;
}
```
Note that _isAnyEmpty()_ internally made a call to isEmpty() method.
JUnit test case for _isAnyEmpty(final CharSequence... css)_ method:
```java
@Test
public void isAnyEmptyTest() {
	assertTrue(StringUtility.isAnyEmpty((String) null));   
	assertFalse(StringUtility.isAnyEmpty((String[]) null));
	assertTrue(StringUtility.isAnyEmpty(null, "foo"));
	assertTrue(StringUtility.isAnyEmpty("", "bar"));   
	assertTrue(StringUtility.isAnyEmpty("bob", ""));     
	assertTrue(StringUtility.isAnyEmpty("  bob  ", null)); 
	assertFalse(StringUtility.isAnyEmpty(" ", "bar"));
	assertFalse(StringUtility.isAnyEmpty("foo", "bar"));    
	assertFalse(StringUtility.isAnyEmpty(new String[]{}));  
	assertTrue(StringUtility.isAnyEmpty(new String[]{""}));
}
```
### 4. _isBlank(final CharSequence cs)_
Checks if a CharSequence is empty (""), null or whitespace only.
This method similar to _isEmpty()_ but additionally check for whitespace.
```java
public static boolean isBlank(final CharSequence cs) {
	int strLen;
	if (cs == null || (strLen = cs.length()) == 0) {
		return true;
	}
	for (int i = 0; i < strLen; i++) {
		if (!Character.isWhitespace(cs.charAt(i))) {
			return false;
		}
	}
	return true;
}
```
JUnit test case for  _isBlank(final CharSequence cs)_ method:
```java
@Test
public void isBlankTest() {
	assertTrue(StringUtility.isBlank(null));
	assertTrue(StringUtility.isBlank(""));
	assertTrue(StringUtility.isBlank(" "));
	assertFalse(StringUtility.isBlank("bob"));
	assertFalse(StringUtility.isBlank("  bob  "));
}
```
### 5. _isNotBlank(final CharSequence cs)_
Checks if a CharSequence is not empty (""), not null and not whitespace only.
```java
public static boolean isNotBlank(final CharSequence cs) {
	return !isBlank(cs);
}
```
Note that this method internally made a call to isBlank() method.

### 6. _isAnyBlank(final CharSequence... css)_
Checks if any of the CharSequences are empty ("") or null or whitespace only.
```java
public static boolean isAnyBlank(final CharSequence... css) {
	 if (css != null && css.length == 0) {
	return false;
  }
  for (final CharSequence cs : css){
	if (isBlank(cs)) {
	  return true;
	}
  }
  return false;
}
```
JUnit test case for this method:
```java
@Test
public void isAnyBlankTest() {
	assertFalse(StringUtility.isAnyBlank((String[]) null));
	assertTrue(StringUtility.isAnyBlank((String) null));
	assertTrue(StringUtility.isAnyBlank(null, "foo"));
	assertTrue(StringUtility.isAnyBlank(null, null));
	assertTrue(StringUtility.isAnyBlank("", "bar"));
	assertTrue(StringUtility.isAnyBlank("bob", ""));
	assertTrue(StringUtility.isAnyBlank("  bob  ", null));
	assertTrue(StringUtility.isAnyBlank(" ", "bar"));
	assertFalse(StringUtility.isAnyBlank(new String[] {}));
	assertTrue(StringUtility.isAnyBlank(new String[] { "" }));
	assertFalse(StringUtility.isAnyBlank("foo", "bar"));
}
```
## Check for Whitespace
### 7. _containsWhitespace(CharSequence seq)_
Check whether the given CharSequence contains any whitespace characters.

Whitespace is defined by Character.isWhitespace(char).

Returns _true_ if the CharSequence is not empty and contains at least 1 (breaking) whitespace character


```java
public static boolean containsWhitespace(final CharSequence seq) {
	if (isEmpty(seq)) {
		return false;
	}
	final int strLen = seq.length();
	for (int i = 0; i < strLen; i++) {
		if (Character.isWhitespace(seq.charAt(i))) {
			return true;
		}
	}
	return false;
}
```
JUnit Test Case:
```java
@Test
public void testContainsWhitespace() {
	assertFalse(StringUtility.containsWhitespace(null));
	assertFalse(StringUtility.containsWhitespace(""));
	assertFalse(StringUtility.containsWhitespace("a"));
	assertFalse(StringUtility.containsWhitespace("abc"));
	assertTrue(StringUtility.containsWhitespace(" "));
	assertTrue(StringUtility.containsWhitespace(" a"));
	assertTrue(StringUtility.containsWhitespace("abc "));
	assertTrue(StringUtility.containsWhitespace("a b"));
	assertTrue(StringUtility.containsWhitespace("a  b"));
}
```
## Trim Methods
### 8. _trimArrayElements( String[] array)_
Trim the elements of the given String array, calling {@code String.trim()} on each of them.
```java
/**
 * Trim the elements of the given {@code String} array,
 * calling {@code String.trim()} on each of them.
 * @param array the original {@code String} array
 * @return the resulting array (of the same size) with trimmed elements
 */
public static String[] trimArrayElements( String[] array) {
	if (isEmpty(array)) {
		return new String[0];
	}

	String[] result = new String[array.length];
	for (int i = 0; i < array.length; i++) {
		String element = array[i];
		result[i] = (element != null ? element.trim() : null);
	}
	return result;
}
```

### 9. _trimWhitespace(String str)_

Trim leading and trailing whitespace from the given String.

```java
/**
 * Trim leading and trailing whitespace from the given {@code String}.
 * @param str the {@code String} to check
 * @return the trimmed {@code String}
 * @see java.lang.Character#isWhitespace
 */
public static String trimWhitespace(String str) {
	if (!hasLength(str)) {
		return str;
	}

	int beginIndex = 0;
	int endIndex = str.length() - 1;

	while (beginIndex <= endIndex && Character.isWhitespace(str.charAt(beginIndex))) {
		beginIndex++;
	}

	while (endIndex > beginIndex && Character.isWhitespace(str.charAt(endIndex))) {
		endIndex--;
	}

	return str.substring(beginIndex, endIndex + 1);
}
```
JUnit test case:
```java
@Test
public void testTrimWhitespace() {
	assertEquals(null, StringUtility.trimWhitespace(null));
	assertEquals("", StringUtility.trimWhitespace(""));
	assertEquals("", StringUtility.trimWhitespace(" "));
	assertEquals("", StringUtility.trimWhitespace("\t"));
	assertEquals("a", StringUtility.trimWhitespace(" a"));
	assertEquals("a", StringUtility.trimWhitespace("a "));
	assertEquals("a", StringUtility.trimWhitespace(" a "));
	assertEquals("a b", StringUtility.trimWhitespace(" a b "));
	assertEquals("a b  c", StringUtility.trimWhitespace(" a b  c "));
}
```

### 10. _trimAllWhitespace(String str)_

Trim all whitespace from the given String: leading, trailing, and in between characters.

```java
/**
 * Trim <i>all</i> whitespace from the given {@code String}:
 * leading, trailing, and in between characters.
 * @param str the {@code String} to check
 * @return the trimmed {@code String}
 * @see java.lang.Character#isWhitespace
 */
public static String trimAllWhitespace(String str) {
	if (!hasLength(str)) {
		return str;
	}

	int len = str.length();
	StringBuilder sb = new StringBuilder(str.length());
	for (int i = 0; i < len; i++) {
		char c = str.charAt(i);
		if (!Character.isWhitespace(c)) {
			sb.append(c);
		}
	}
	return sb.toString();
}
```
JUnit test case:
```java
@Test
public void testTrimAllWhitespace() {
	assertEquals("", StringUtility.trimAllWhitespace(""));
	assertEquals("", StringUtility.trimAllWhitespace(" "));
	assertEquals("", StringUtility.trimAllWhitespace("\t"));
	assertEquals("a", StringUtility.trimAllWhitespace(" a"));
	assertEquals("a", StringUtility.trimAllWhitespace("a "));
	assertEquals("a", StringUtility.trimAllWhitespace(" a "));
	assertEquals("ab", StringUtility.trimAllWhitespace(" a b "));
	assertEquals("abc", StringUtility.trimAllWhitespace(" a b  c "));
}
```
## Alpha, Numeric and Case Related Methods
### 11. _uppercaseFirstChar(String in)_
Returns the input argument, but ensures the first character is capitalized (if possible).

**Parameters:**in the string to uppercase the first character.

**Returns:**the input argument, but with the first character capitalized (if possible).
```java
/**
 * Returns the input argument, but ensures the first character is capitalized (if possible).
 * @param in the string to uppercase the first character.
 * @return the input argument, but with the first character capitalized (if possible).
 * @since 1.2
 */
public static String uppercaseFirstChar(String in) {
	if (in == null || in.length() == 0) {
		return in;
	}
	int length = in.length();
	StringBuilder sb = new StringBuilder(length);

	sb.append(Character.toUpperCase(in.charAt(0)));
	if (length > 1) {
		String remaining = in.substring(1);
		sb.append(remaining);
	}
	return sb.toString();
}
```
JUnit test case:
```java
@Test
public void uppercaseFirstCharTest() {
	assertEquals("Javaguides", StringUtility.uppercaseFirstChar("javaguides"));
	assertEquals("Java", StringUtility.uppercaseFirstChar("java"));
	System.out.println(StringUtility.uppercaseFirstChar("javaguides"));
}
```

### 12. _isAlphaSpace(CharSequence cs)_


Checks if the CharSequence contains only Unicode letters and space (' ').

null will return false An empty CharSequence (length()=0) will return true.

```java
public static boolean isAlphaSpace(final CharSequence cs) {
	if (cs == null) {
		return false;
	}
	final int sz = cs.length();
	for (int i = 0; i < sz; i++) {
		if (!Character.isLetter(cs.charAt(i)) && cs.charAt(i) != ' ') {
			return false;
		}
	}
	return true;
}
```
JUnit test case:
```java
@Test
public void testIsAlphaspace() {
	assertFalse(StringUtility.isAlphaSpace(null));
	assertTrue(StringUtility.isAlphaSpace(""));
	assertTrue(StringUtility.isAlphaSpace(" "));
	assertTrue(StringUtility.isAlphaSpace("a"));
	assertTrue(StringUtility.isAlphaSpace("A"));
	assertTrue(StringUtility.isAlphaSpace("kgKgKgKgkgkGkjkjlJlOKLgHdGdHgl"));
	assertTrue(StringUtility.isAlphaSpace("ham kso"));
	assertFalse(StringUtility.isAlphaSpace("1"));
	assertFalse(StringUtility.isAlphaSpace("hkHKHik6iUGHKJgU7tUJgKJGI87GIkug"));
	assertFalse(StringUtility.isAlphaSpace("_"));
	assertFalse(StringUtility.isAlphaSpace("hkHKHik*khbkuh"));
}
```

### 13. _isAlphanumericSpace(CharSequence cs)_

Checks if the CharSequence contains only Unicode letters, digits or space (' ').

null will return false. An empty CharSequence (length()=0) will return true.

```java
public static boolean isAlphanumericSpace(final CharSequence cs) {
	if (cs == null) {
		return false;
	}
	final int sz = cs.length();
	for (int i = 0; i < sz; i++) {
		if (!Character.isLetterOrDigit(cs.charAt(i)) && cs.charAt(i) != ' ') {
			return false;
		}
	}
	return true;
}
```
JUnit test case:
```java
@Test
public void testIsAlphanumericSpace() {
	assertFalse(StringUtility.isAlphanumericSpace(null));
	assertTrue(StringUtility.isAlphanumericSpace(""));
	assertTrue(StringUtility.isAlphanumericSpace(" "));
	assertTrue(StringUtility.isAlphanumericSpace("a"));
	assertTrue(StringUtility.isAlphanumericSpace("A"));
	assertTrue(StringUtility.isAlphanumericSpace("kgKgKgKgkgkGkjkjlJlOKLgHdGdHgl"));
	assertTrue(StringUtility.isAlphanumericSpace("ham kso"));
	assertTrue(StringUtility.isAlphanumericSpace("1"));
	assertTrue(StringUtility.isAlphanumericSpace("hkHKHik6iUGHKJgU7tUJgKJGI87GIkug"));
	assertFalse(StringUtility.isAlphanumericSpace("_"));
	assertFalse(StringUtility.isAlphanumericSpace("hkHKHik*khbkuh"));
}
```

### 14. _isNumeric(CharSequence cs)_

Checks if the CharSequence contains only Unicode digits. A decimal point is not a Unicode digit and returns false.

null will return false. An empty CharSequence (length()=0) will return false.

Note that the method does not allow for a leading sign, either positive or negative. Also, if a String passes the numeric test, it may still generate a NumberFormatException when parsed by Integer.parseInt or Long.parseLong, e.g. if the value is outside the range for int or long respectively.

```java
public static boolean isNumeric(final CharSequence cs) {
	if (isEmpty(cs)) {
		return false;
	}
	final int sz = cs.length();
	for (int i = 0; i < sz; i++) {
		if (!Character.isDigit(cs.charAt(i))) {
			return false;
		}
	}
	return true;
}
```
JUnit test case:
```java
@Test
public void testIsNumeric() {
	assertFalse(StringUtility.isNumeric(null));
	assertFalse(StringUtility.isNumeric(""));
	assertFalse(StringUtility.isNumeric(" "));
	assertFalse(StringUtility.isNumeric("a"));
	assertFalse(StringUtility.isNumeric("A"));
	assertFalse(StringUtility.isNumeric("kgKgKgKgkgkGkjkjlJlOKLgHdGdHgl"));
	assertFalse(StringUtility.isNumeric("ham kso"));
	assertTrue(StringUtility.isNumeric("1"));
	assertTrue(StringUtility.isNumeric("1000"));
	assertTrue(StringUtility.isNumeric("\u0967\u0968\u0969"));
	assertFalse(StringUtility.isNumeric("\u0967\u0968 \u0969"));
	assertFalse(StringUtility.isNumeric("2.3"));
	assertFalse(StringUtility.isNumeric("10 00"));
	assertFalse(StringUtility.isNumeric("hkHKHik6iUGHKJgU7tUJgKJGI87GIkug"));
	assertFalse(StringUtility.isNumeric("_"));
	assertFalse(StringUtility.isNumeric("hkHKHik*khbkuh"));
	assertFalse(StringUtility.isNumeric("+123"));
	assertFalse(StringUtility.isNumeric("-123"));
}
```

### 15. _isNumericSpace(CharSequence cs)_

Checks if the CharSequence contains only Unicode digits or space (' '). A decimal point is not a Unicode digit and returns false.

null will return false. An empty CharSequence (length()=0) will return true.

```java
public static boolean isNumericSpace(final CharSequence cs) {
	if (cs == null) {
		return false;
	}
	final int sz = cs.length();
	for (int i = 0; i < sz; i++) {
		if (!Character.isDigit(cs.charAt(i)) && cs.charAt(i) != ' ') {
			return false;
		}
	}
	return true;
}
```
JUnit test case:
```java
@Test
public void testIsNumericSpace() {
	assertFalse(StringUtility.isNumericSpace(null));
	assertTrue(StringUtility.isNumericSpace(""));
	assertTrue(StringUtility.isNumericSpace(" "));
	assertFalse(StringUtility.isNumericSpace("a"));
	assertFalse(StringUtility.isNumericSpace("A"));
	assertFalse(StringUtility.isNumericSpace("kgKgKgKgkgkGkjkjlJlOKLgHdGdHgl"));
	assertFalse(StringUtility.isNumericSpace("ham kso"));
	assertTrue(StringUtility.isNumericSpace("1"));
	assertTrue(StringUtility.isNumericSpace("1000"));
	assertFalse(StringUtility.isNumericSpace("2.3"));
	assertTrue(StringUtility.isNumericSpace("10 00"));
	assertTrue(StringUtility.isNumericSpace("\u0967\u0968\u0969"));
	assertTrue(StringUtility.isNumericSpace("\u0967\u0968 \u0969"));
	assertFalse(StringUtility.isNumericSpace("hkHKHik6iUGHKJgU7tUJgKJGI87GIkug"));
	assertFalse(StringUtility.isNumericSpace("_"));
	assertFalse(StringUtility.isNumericSpace("hkHKHik*khbkuh"));
}
```
## File Related String Utility Methods
### 16. _fromBufferedReader(BufferedReader bufferedReader)_

Converts a BufferedReader into a String.

```java
public static String fromBufferedReader(BufferedReader bufferedReader) {
	StringBuffer sb = new StringBuffer();

	try {
		String line = bufferedReader.readLine();

		while (line != null) {
			sb.append(line);
			line = bufferedReader.readLine();
			if (line != null) {
				sb.append("\n");
			}
		}
	} catch (IOException e) {
		// replace this with log.error
		e.printStackTrace();
	}

	return sb.toString();
}
```
### 17. _fromInputStream(InputStream inputStream)_

Converts an InputStream into a String.

```java
public static String fromInputStream(InputStream inputStream) {
	InputStreamReader inputStreamReader = new InputStreamReader(inputStream);
	BufferedReader bufferedReader = new BufferedReader(inputStreamReader);
	return fromBufferedReader(bufferedReader);
}
```
## String Array related Utility Methods
Note that this method internally made a call to fromBufferedReader(bufferedReader) method.

### 18. _arrayToMap(String[][] array)_
Converts a 2 dimensional array into a map where the first dimension is 2 cell String array containing key and value respectively. Any array with fewer than 2 elements is ignored.

```java
public static Map<String, String> arrayToMap(String[][] array) {
	Map<String, String> map = new HashMap<String, String>();

	for (String[] pair : array) {
		if (pair.length > 1) {
			// got a pair, add to map
			map.put(pair[0], pair[1]);
		}
	}

	return map;
}
```
### 19. _startsWith(String[] array, String startsWith)_
Searches through a given String array and returns an element that starts with the supplied startsWith string. This method ignores the case. If no match can be found then an empty String is returned.

```java
public static String startsWith(String[] array, String startsWith) {
	String lcStartsWith = startsWith.toLowerCase();
	for (String element : array) {
		if (element.toLowerCase().startsWith(lcStartsWith)) {
			return element;
		}
	}

	return "";
}
```
## Character related Utility Methods
### 20. _trimLeadingCharacter(String str, char leadingCharacter)_
rim all occurrences of the supplied leading character from the given String.
```java
/**
 * Trim all occurrences of the supplied leading character from the given {@code String}.
 * @param str the {@code String} to check
 * @param leadingCharacter the leading character to be trimmed
 * @return the trimmed {@code String}
 */
public static String trimLeadingCharacter(String str, char leadingCharacter) {
	if (!hasLength(str)) {
		return str;
	}

	StringBuilder sb = new StringBuilder(str);
	while (sb.length() > 0 && sb.charAt(0) == leadingCharacter) {
		sb.deleteCharAt(0);
	}
	return sb.toString();
}
```
JUnit test case:
```java
@Test
public void testTrimLeadingCharacter() {
	assertEquals(null, StringUtility.trimLeadingCharacter(null, ' '));
	assertEquals("", StringUtility.trimLeadingCharacter("", ' '));
	assertEquals("", StringUtility.trimLeadingCharacter(" ", ' '));
	assertEquals("\t", StringUtility.trimLeadingCharacter("\t", ' '));
	assertEquals("a", StringUtility.trimLeadingCharacter(" a", ' '));
	assertEquals("a ", StringUtility.trimLeadingCharacter("a ", ' '));
	assertEquals("a ", StringUtility.trimLeadingCharacter(" a ", ' '));
	assertEquals("a b ", StringUtility.trimLeadingCharacter(" a b ", ' '));
	assertEquals("a b  c ", StringUtility.trimLeadingCharacter(" a b  c ", ' '));
}
```
### 21. _trimTrailingCharacter(String str, char trailingCharacter)_
Trim all occurrences of the supplied trailing character from the given String.
```java
/**
 * Trim all occurrences of the supplied trailing character from the given {@code String}.
 * @param str the {@code String} to check
 * @param trailingCharacter the trailing character to be trimmed
 * @return the trimmed {@code String}
 */
public static String trimTrailingCharacter(String str, char trailingCharacter) {
	if (!hasLength(str)) {
		return str;
	}

	StringBuilder sb = new StringBuilder(str);
	while (sb.length() > 0 && sb.charAt(sb.length() - 1) == trailingCharacter) {
		sb.deleteCharAt(sb.length() - 1);
	}
	return sb.toString();
}
```
JUnit test case:
```java
@Test
public void testTrimTrailingCharacter() {
	assertEquals(null, StringUtility.trimTrailingCharacter(null, ' '));
	assertEquals("", StringUtility.trimTrailingCharacter("", ' '));
	assertEquals("", StringUtility.trimTrailingCharacter(" ", ' '));
	assertEquals("\t", StringUtility.trimTrailingCharacter("\t", ' '));
	assertEquals("a", StringUtility.trimTrailingCharacter("a ", ' '));
	assertEquals(" a", StringUtility.trimTrailingCharacter(" a", ' '));
	assertEquals(" a", StringUtility.trimTrailingCharacter(" a ", ' '));
	assertEquals(" a b", StringUtility.trimTrailingCharacter(" a b ", ' '));
	assertEquals(" a b  c", StringUtility.trimTrailingCharacter(" a b  c ", ' '));
}
```
## Other Utility  Methods
### 22. _startsWithIgnoreCase( String str,  String prefix)_
Test if the given String starts with the specified prefix, ignoring upper/lower case.
```java
/**
 * Test if the given {@code String} starts with the specified prefix,
 * ignoring upper/lower case.
 * @param str the {@code String} to check
 * @param prefix the prefix to look for
 * @see java.lang.String#startsWith
 */
public static boolean startsWithIgnoreCase( String str,  String prefix) {
	return (str != null && prefix != null && str.length() >= prefix.length() &&
			str.regionMatches(true, 0, prefix, 0, prefix.length()));
}
```
### 23. _quote( String str)_
Quote the given String with single quotes.
```java
/**
 * Quote the given {@code String} with single quotes.
 * @param str the input {@code String} (e.g. "myString")
 * @return the quoted {@code String} (e.g. "'myString'"),
 * or {@code null} if the input was {@code null}
 */

public static String quote( String str) {
	return (str != null ? "'" + str + "'" : null);
}
```
### 24. _quoteIfString( Object obj)_
Turn the given Object into a String with single quotes if it is a String; keeping the Object as-is else.
```java
/**
 * Turn the given Object into a {@code String} with single quotes
 * if it is a {@code String}; keeping the Object as-is else.
 * @param obj the input Object (e.g. "myString")
 * @return the quoted {@code String} (e.g. "'myString'"),
 * or the input object as-is if not a {@code String}
 */

public static Object quoteIfString( Object obj) {
	return (obj instanceof String ? quote((String) obj) : obj);
}

```
### 25. _mergeStringArrays(String array1[], String array2[])_
```java
/**
 * This String utility or util method can be used to merge 2 arrays of
 * string values. If the input arrays are like this array1 = {"a", "b" ,
 * "c"} array2 = {"c", "d", "e"} Then the output array will have {"a", "b" ,
 * "c", "d", "e"}
 * 
 * This takes care of eliminating duplicates and checks null values.
 * 
 * @param values
 * @return
 */
public static String[] mergeStringArrays(String array1[], String array2[]) {

	if (array1 == null || array1.length == 0)
		return array2;
	if (array2 == null || array2.length == 0)
		return array1;
	List<String> array1List = Arrays.asList(array1);
	List<String> array2List = Arrays.asList(array2);
	List<String> result = new ArrayList<String>(array1List);
	List<String> tmp = new ArrayList<String>(array1List);
	tmp.retainAll(array2List);
	result.removeAll(tmp);
	result.addAll(array2List);
	return ((String[]) result.toArray(new String[result.size()]));
}

public static void main(String[] args) {
	String[] strArray = mergeStringArrays(new String[] {"abc","xyz","pqr"}, new String[] {"ABC","PQR"});
	for(String string : strArray){
		System.out.println(string);
	}
}
```
Output:
```
abc
xyz
pqr
ABC
PQR
```
The java.lang.String class default implementation has startsWith and endsWith() methods which perform case sensitive comparison, Below are two functions, which can be used to do the same startsWith/endsWith check ignoring the case.

### 26. _endsWithIgnoreCase(String str, String suffix)_
Check a String ends with another string ignoring the case.
```java
/**
* Check a String ends with another string ignoring the case.
*
* @param str
* @param suffix
* @return
*/
public static boolean endsWithIgnoreCase(String str, String suffix) {

    if (str == null || suffix == null) {
        return false;
    }
    if (str.endsWith(suffix)) {
        return true;
    }
    if (str.length() < suffix.length()) {
        return false;
    } else {
        return str.toLowerCase().endsWith(suffix.toLowerCase());
    }
}

```
### 27. _startsWithIgnoreCase(String str, String prefix)_
Check a String starts with another string ignoring the case.
```java
/**
* Check a String starts with another string ignoring the case.
*
* @param str
* @param prefix
* @return
*/

public static boolean startsWithIgnoreCase(String str, String prefix) {

    if (str == null || prefix == null) {
        return false;
    }
    if (str.startsWith(prefix)) {
        return true;
    }
    if (str.length() < prefix.length()) {
        return false;
    } else {
        return str.toLowerCase().startsWith(prefix.toLowerCase());
    }
}
```
Do comment, if you know any other commonly used String Utility methods so that every can refer it.