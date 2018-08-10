In this post, we will write Java program to reverse each world of a String.

The logic is very simple. just follow below steps:
1. Split the sentence using split method, split method returns String Array.
2. Iterate over String array and which internally makes a call to _reverseWithStringConcat() method_
3. The _reverseWithStringConcat() method_ is responsible to reverse each word and return the same
4. Concatenated reverse words
5. Call _display()_ method to print original and reverse strings

```java
/**
 * Java Program To Reverse Each Word Of A String.
 * 
 * @author javaguides.net
 *
 */
public class ReverseEachWord {
	public static void main(String[] args) {
		
		reverseEachWord("java guides");
		
		reverseEachWord("I am string not reversed");
        
		reverseEachWord("Reverse Me");
        
	}

	private static String reverseEachWord(String originalStr) {

		// split the sentence by words using split method
		String[] words = originalStr.split(" ");

		String reverseStr = "";

		// Iterate over String array
		for (String word : words) {
			// reverse each word by calling reverseWithStringConcat method
			reverseStr = reverseStr + reverseWithStringConcat(word) + " ";
		}
		
		display(originalStr, reverseStr);
		return reverseStr;
	}

	private static final void display(String original , String reverse){
		System.out.println(original);
		System.out.println(reverse);
		System.out.println("----------------------------");
	}
	private static final String reverseWithStringConcat(String string) {
		String reverseWord = "";
		for (int i = (string.length() - 1); i >= 0; i--) {
			reverseWord = reverseWord + string.charAt(i);
		}
		return reverseWord;
	}
}
```
Output:
```
java guides
avaj sediug 
----------------------------
I am string not reversed
I ma gnirts ton desrever 
----------------------------
Reverse Me
esreveR eM 
----------------------------
```
In this program, we have used only String (not _StringBuilder or StringBuffer_). If you are using this program in your day to day provides then we suggest you to use _Stringbuilder_ for concatenation.

### Using StringBuilder
```java
public class ReverseEachWord {
	public static void main(String[] args) {
		
		reverseEachWord("java guides");
		
		reverseEachWord("I am string not reversed");
        
		reverseEachWord("Reverse Me");
        
	}

	private static String reverseEachWord(String originalStr) {

		// split the sentence by words using split method
		String[] words = originalStr.split(" ");

		StringBuilder reverseStr = new StringBuilder();

		// Iterate over String array
		for (String word : words) {
			// reverse each word by calling reverseWithStringConcat method
			StringBuilder temp = new StringBuilder(word);
			reverseStr.append(temp.reverse());
			reverseStr.append(" ");
		}
		
		display(originalStr, reverseStr.toString());
		return reverseStr.toString();
	}

	private static final void display(String original , String reverse){
		System.out.println(original);
		System.out.println(reverse);
		System.out.println("----------------------------");
	}
}
```
Output:
```
java guides
avaj sediug 
----------------------------
I am string not reversed
I ma gnirts ton desrever 
----------------------------
Reverse Me
esreveR eM 
----------------------------
```
You can optimize above program logic.
