- They are special character combinations in programming that have a different meaning than their literal ones.
- They begin with a backslash, `\`, followed by one or more characters that define the meaning of the sequence. 
- They are useful for including characters with special meaning such as quotes, newlines, and backslashes themselves.
- They allow programmers to format strings and control the output in a way that is not possible with standard character sequences.

# Common escape sequences:

| **Escape sequence** | **Description**                                 |
| ------------------- | ----------------------------------------------- |
| `\n`                | Newline (line feed)                             |
| `\t`                | Horizontal tab                                  |
| `\\`                | Backslash                                       |
| `\'`                | Single quote                                    |
| `\"`                | Double quote                                    |
| `\r`                | [[Carriage return]]                             |
| `\b`                | Backspace                                       |
| `\a`                | Alert (bell sound)                              |
| `\0`                | Null character                                  |
| `\xhh`              | Character represented by hexadecimal value 'hh' |
| `\ooo`              | Character represented by octal value 'ooo'      |
- The backslash `\` is called the escape character because it "escapes" the normal interpretation of the character that follows it. 
- The compiler recognizes the escape sequence and replaces it with the corresponding character or performs any specific action.
# Purpose of escape sequences:
- **Representing special characters:** They allow you to include characters that are difficult or impossible to type directly, such as control characters or non-printable characters.
- **Improving readability:** They provide a clear way of representation of special characters within a string or character literals.
- **Enabling string manipulation:** They are often used in string manipulation functions and regular expressions to match or replace special characters.
- **Providing control over output:** They allow you to control and format the output, such as inserting newlines or tabs.
# Escape sequences in different languages
- In `C` and `C++`, escape sequences are defined in `<cstdio>` header and commonly used in `printf` and `cout` statements.
- In Java, escape sequences are used in string literals and character literals. They are defined in the Java Language Specification.
- In Python, these sequences are used in string literals and are defined in the Python documentation.
- In Bash (Unix Shell), they are used to control the terminal output and are defined in the bash reference manual.