# EX 16 Sort the Elements of a Stack in Ascending Order.
## DATE: 24-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to sort the elements of a given stack in ascending order.

## Algorithm
1. Start the program and import `java.util.Scanner`.
2. Define a `Stack` class with integer array `arr` and `top` pointer initialized to `-1`.
3. Implement `push`, `pop`, `peek`, and `isEmpty` operations with overflow/underflow checks.
4. Implement `sort()` to arrange stack elements so the smallest element is on top (using nested loops to swap elements in `arr[0..top]`).
5. Read input integers, push them onto the stack, call `sort()`, pop/print the elements in ascending order, and stop.

## Program:
```java
/*
Program to sort the elements of a stack in ascending order
*/
import java.util.Scanner;

public class Stack {
    private int[] arr;
    private int top;

    // Constructor
    public Stack(int size) {
        arr = new int[size];
        top = -1;
    }

    // Push element to stack
    public void push(int num) {
        if (top == arr.length - 1) {
            System.out.println("Stack is full");
        } else {
            arr[++top] = num;
        }
    }

    // Pop element from stack
    public int pop() {
        if (top == -1) {
            System.out.println("Stack Underflow");
            return -1;
        } else {
            return arr[top--];
        }
    }

    // Peek top element
    public int peek() {
        if (top == -1) {
            System.out.println("Stack is empty");
            return -1;
        } else {
            return arr[top];
        }
    }

    // Check if stack is empty
    public boolean isEmpty() {
        return top == -1;
    }

    // Sort so smallest is on top
    public void sort() {
        for (int i = 0; i <= top; i++) {
            for (int j = i + 1; j <= top; j++) {
                if (arr[i] < arr[j]) {
                    int temp = arr[i];
                    arr[i] = arr[j];
                    arr[j] = temp;
                }
            }
        }
    }
}
```
## output:

<img width="947" height="206" alt="image" src="https://github.com/user-attachments/assets/708a565e-0252-4076-a2fe-0d3d823436d2" />

## result:
Thus, the Java program to sort the elements of a stack in ascending order is implemented successfully.
