# Experiment 19 Design Front Middle Back Queue
## DATE: 03-12-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To implement the `FrontMiddleBackQueue` class in Java supporting `pushFront`, `pushMiddle`, `pushBack`, `popFront`, `popMiddle`, and `popBack` operations, returning `-1` when popping from an empty queue.

## Algorithm
1. Start the program and import `java.util.*`.
2. Define `FrontMiddleBackQueue` with a `LinkedList<Integer> deque` to store elements.
3. Implement `pushFront(int val)` using `deque.addFirst(val)`.
4. Implement `pushMiddle(int val)` by computing `mid = deque.size() / 2` and inserting at `deque.add(mid, val)`.
5. Implement `pushBack(int val)` using `deque.addLast(val)`.
6. Implement `popFront()`: if empty return `-1`, else remove and return `deque.removeFirst()`.
7. Implement `popMiddle()`: if empty return `-1`, compute `mid = (deque.size() - 1) / 2` (first middle element when even), and remove/return `deque.remove(mid)`.
8. Implement `popBack()`: if empty return `-1`, else remove and return `deque.removeLast()`.

## Program:
```java
/*
Program to implement FrontMiddleBackQueue
Developed by: Arjun K
RegisterNumber: 212224040028
*/
import java.util.*;

public class FrontMiddleBackQueue {
    private LinkedList<Integer> deque;

    public FrontMiddleBackQueue() {
        deque = new LinkedList<>();
    }

    public void pushFront(int val) {
        deque.addFirst(val);
    }

    public void pushMiddle(int val) {
        int mid = deque.size() / 2;
        deque.add(mid, val);
    }

    public void pushBack(int val) {
        deque.addLast(val);
    }

    public int popFront() {
        if (deque.isEmpty()) return -1;
        return deque.removeFirst();
    }

    public int popMiddle() {
        if (deque.isEmpty()) return -1;
        int mid = (deque.size() - 1) / 2;
        return deque.remove(mid);
    }

    public int popBack() {
        if (deque.isEmpty()) return -1;
        return deque.removeLast();
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        FrontMiddleBackQueue q = new FrontMiddleBackQueue();
        int n = sc.nextInt();
        sc.nextLine(); // consume newline
        for (int i = 0; i < n; i++) {
            String line = sc.nextLine().trim();
            if (line.startsWith("pushFront")) {
                q.pushFront(Integer.parseInt(line.split("\\s+")[1]));
            } else if (line.startsWith("pushMiddle")) {
                q.pushMiddle(Integer.parseInt(line.split("\\s+")[1]));
            } else if (line.startsWith("pushBack")) {
                q.pushBack(Integer.parseInt(line.split("\\s+")[1]));
            } else if (line.equals("popFront")) {
                System.out.println(q.popFront());
            } else if (line.equals("popMiddle")) {
                System.out.println(q.popMiddle());
            } else if (line.equals("popBack")) {
                System.out.println(q.popBack());
            }
        }
        sc.close();
    }
}
```
## output:

<img width="955" height="552" alt="image" src="https://github.com/user-attachments/assets/6d3f222c-f8e2-44d9-bf28-9520954fcf71" />

## result:
Thus, the Java program to generate a bitonic sequence of length N from [L, R] is implemented successfully.
