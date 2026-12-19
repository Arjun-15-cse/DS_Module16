# EX 17 Infix to Postfix Conversion.
## DATE: 24-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to convert an infix expression to postfix form using a stack.

## Algorithm
1. Start the program and import `Scanner` and `Stack` from `java.util`.
2. Define `prec(char c)` to return operator precedence: `3` for `^`, `2` for `/` and `*`, `1` for `+` and `-`, and `-1` otherwise.
3. In `infixToPostfix(String s)`, initialize an empty `result` string and a `Stack<Character>`.
4. Scan each character `c` in `s`:
   - If `c` is a letter or digit, append it to `result`.
   - If `c == '('`, push it onto the stack.
   - If `c == ')'`, pop and append operators until `'('` is on top, then pop `'('`.
   - Otherwise, while the stack is not empty and `prec(c) <= prec(stack.peek())`, pop and append to `result`, then push `c`.
5. Pop and append all remaining operators from the stack to `result`, then return `result`.
6. In `main`, read the expression, strip whitespace, call `infixToPostfix`, print `"Postfix expression: " + postfix`, and close the scanner.

## Program:
```java
/*
Program to convert an Infix expression to Postfix form
*/
import java.util.Scanner;
import java.util.Stack;

public class InfixToPostfix {
    static int prec(char c) {
        if (c == '^') return 3;
        else if (c == '/' || c == '*') return 2;
        else if (c == '+' || c == '-') return 1;
        else return -1;
    }

    static String infixToPostfix(String s) {
        String result = "";
        Stack<Character> stack = new Stack<>();
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (Character.isLetterOrDigit(c)) {
                result += c;
            } else if (c == '(') {
                stack.push(c);
            } else if (c == ')') {
                while (!stack.isEmpty() && stack.peek() != '(') {
                    result += stack.pop();
                }
                stack.pop();
            } else {
                while (!stack.isEmpty() && prec(c) <= prec(stack.peek())) {
                    result += stack.pop();
                }
                stack.push(c);
            }
        }
        while (!stack.isEmpty()) {
            result += stack.pop();
        }
        return result;
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String exp = scanner.nextLine().replaceAll("\\s+", ""); // remove any whitespace
        String postfix = infixToPostfix(exp);
        System.out.println("Postfix expression: " + postfix);
        scanner.close();
    }
}
```
## output:

<img width="951" height="196" alt="image" src="https://github.com/user-attachments/assets/bd57234d-9013-48c2-ba15-79efd32a7e24" />

## result:
Thus, the Java program to convert an infix expression to postfix form is implemented successfully.
