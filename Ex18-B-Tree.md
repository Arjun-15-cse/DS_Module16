# EX 18 Array-Based Queue Implementation.
## DATE: 03-12-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to implement a Queue data structure using an array supporting enqueue, dequeue, peek, and display operations until EOF.

## Algorithm
1. Start the program and import `java.util.Scanner`.
2. Define an `ArrayQueue` class with `queue` array, `front`, `rear`, `size`, and `capacity`.
3. Implement `enqueue(int x)`:
   - If `isFull()`, print `"Queue is full! Cannot enqueue " + x`.
   - Else, set `rear = (rear + 1) % capacity`, store `queue[rear] = x`, increment `size`, and print `x + " enqueued"`.
4. Implement `dequeue()`:
   - If `isEmpty()`, print `"Queue is empty! Cannot dequeue."`.
   - Else, print `queue[front] + " dequeued"`, update `front = (front + 1) % capacity`, and decrement `size`.
5. Implement `peek()`:
   - If `isEmpty()`, print `"Queue is empty!"`; else print `"Front element: " + queue[front]`.
6. Implement `display()`:
   - If `isEmpty()`, print `"Queue is empty!"`; else print elements from `front` to `rear` using `(front + i) % capacity` separated by spaces.
7. In `main`, read `capacity`, initialize `ArrayQueue`, process commands (`1 x`, `2`, `3`, `4`) in a `switch` statement until EOF, and close the scanner.

## Program:
```java
/*
Program to implement a Queue data structure using an array
*/
import java.util.Scanner;

public class ArrayQueue {
    private int[] queue;
    private int front;
    private int rear;
    private int size;
    private int capacity;

    public ArrayQueue(int capacity) {
        this.capacity = capacity;
        this.queue = new int[capacity];
        this.front = 0;
        this.rear = -1;
        this.size = 0;
    }

    public boolean isFull() {
        return size == capacity;
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public void enqueue(int x) {
        if (isFull()) {
            System.out.println("Queue is full! Cannot enqueue " + x);
            return;
        }
        rear = (rear + 1) % capacity;
        queue[rear] = x;
        size++;
        System.out.println(x + " enqueued");
    }

    public void dequeue() {
        if (isEmpty()) {
            System.out.println("Queue is empty! Cannot dequeue.");
            return;
        }
        System.out.println(queue[front] + " dequeued");
        front = (front + 1) % capacity;
        size--;
    }

    public void peek() {
        if (isEmpty()) {
            System.out.println("Queue is empty!");
            return;
        }
        System.out.println("Front element: " + queue[front]);
    }

    public void display() {
        if (isEmpty()) {
            System.out.println("Queue is empty!");
            return;
        }
        for (int i = 0; i < size; i++) {
            System.out.print(queue[(front + i) % capacity]);
            if (i < size - 1) {
                System.out.print(" ");
            }
        }
        System.out.println();
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int cap = sc.nextInt();
        ArrayQueue q = new ArrayQueue(cap);
        while (sc.hasNext()) {
            int command = sc.nextInt();
            switch (command) {
                case 1:
                    int val = sc.nextInt();
                    q.enqueue(val);
                    break;
                case 2:
                    q.dequeue();
                    break;
                case 3:
                    q.peek();
                    break;
                case 4:
                    q.display();
                    break;
                default:
                    System.out.println("Invalid command: " + command);
            }
        }
        sc.close();
    }
}
```
## output:

<img width="954" height="785" alt="image" src="https://github.com/user-attachments/assets/1d6ea143-c476-4d89-9c4a-3b6c4bcb649b" />

## result:
Thus, the Java program to implement an array-based queue is implemented successfully.
