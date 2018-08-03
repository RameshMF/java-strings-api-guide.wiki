Let's first learn some basics to better understand StringTokenizer Class.
 
The processing of text often consists of parsing a formatted input string. 

### What is Parsing?
_Parsing_ is the division of text into a set of discrete parts, or tokens, which in a certain sequence can convey a semantic meaning. The StringTokenizer class provides the first step in this parsing process, often called the lexer (lexical analyzer) or scanner. 

_StringTokenizer_ implements the _Enumeration_ interface. Therefore, given an input string, you can enumerate the individual tokens contained in it using StringTokenizer.

### How to use StringTokenizer?
To use StringTokenizer, you specify an input string and a string that contains delimiters. Delimiters are characters that separate tokens. Each character in the delimiters string is considered a valid delimiter—for example, ",;:" sets the delimiters to a comma, semicolon, and colon. The default set of delimiters consists of the whitespace characters: space, tab, form feed, newline, and carriage return.

