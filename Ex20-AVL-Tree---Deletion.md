# EX 20 Trapping Rain Water II.
## DATE: 03-12-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to compute the volume of trapped rain water in a 2D elevation map (`heightMap`) using a min-heap (`PriorityQueue`) boundary BFS / Dijkstra-style approach.

## Algorithm
1. Start the program and import `java.util.*`.
2. Read `rows` and `cols`, allocate `heightMap[rows][cols]`, and read all elevation values row-wise.
3. In `trapRainWater(int[][] heightMap)`:
   - If `numRows < 3 || numCols < 3`, return `0`.
   - Maintain a `visited` boolean matrix and a min-heap `PriorityQueue<Cell>` ordered by cell height.
   - Push all boundary cells (first/last column and first/last row) into `pq` and mark them visited.
   - Define `dRow = {0, 0, -1, 1}` and `dCol = {-1, 1, 0, 0}`.
   - While `pq` is not empty:
     - Poll the lowest-height boundary `Cell`.
     - For each 4-directional neighbor `(nr, nc)` within bounds and unvisited:
       - Mark `(nr, nc)` visited.
       - Add `Math.max(0, cell.height - heightMap[nr][nc])` to `water`.
       - Push `new Cell(Math.max(heightMap[nr][nc], cell.height), nr, nc)` into `pq`.
4. Print `"Trapped Rain Water: " + result` and stop.

## Program:
```java
/*
Program to solve Trapping Rain Water II using a min-heap boundary traversal
Developed by: Arjun K
RegisterNumber: 212224040028
*/
import java.util.*;

public class TrappingRainWater {
    static class Cell implements Comparable<Cell> {
        int height;
        int row;
        int col;

        Cell(int height, int row, int col) {
            this.height = height;
            this.row = row;
            this.col = col;
        }

        @Override
        public int compareTo(Cell other) {
            return Integer.compare(this.height, other.height);
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int rows = sc.nextInt();
        int cols = sc.nextInt();
        int[][] heightMap = new int[rows][cols];
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                heightMap[i][j] = sc.nextInt();
            }
        }
        int result = trapRainWater(heightMap);
        System.out.println("Trapped Rain Water: " + result);
        sc.close();
    }

    public static int trapRainWater(int[][] heightMap) {
        int[] dRow = {0, 0, -1, 1};
        int[] dCol = {-1, 1, 0, 0};
        int numRows = heightMap.length;
        int numCols = heightMap[0].length;

        if (numRows < 3 || numCols < 3) return 0;

        boolean[][] visited = new boolean[numRows][numCols];
        PriorityQueue<Cell> pq = new PriorityQueue<>();

        for (int i = 0; i < numRows; i++) {
            pq.add(new Cell(heightMap[i][0], i, 0));
            pq.add(new Cell(heightMap[i][numCols - 1], i, numCols - 1));
            visited[i][0] = true;
            visited[i][numCols - 1] = true;
        }

        for (int j = 0; j < numCols; j++) {
            pq.add(new Cell(heightMap[0][j], 0, j));
            pq.add(new Cell(heightMap[numRows - 1][j], numRows - 1, j));
            visited[0][j] = true;
            visited[numRows - 1][j] = true;
        }

        int totalWater = 0;
        while (!pq.isEmpty()) {
            Cell curr = pq.poll();
            for (int d = 0; d < 4; d++) {
                int nr = curr.row + dRow[d];
                int nc = curr.col + dCol[d];
                if (nr >= 0 && nr < numRows && nc >= 0 && nc < numCols && !visited[nr][nc]) {
                    visited[nr][nc] = true;
                    totalWater += Math.max(0, curr.height - heightMap[nr][nc]);
                    pq.add(new Cell(Math.max(heightMap[nr][nc], curr.height), nr, nc));
                }
            }
        }
        return totalWater;
    }
}
```
## output:

<img width="979" height="856" alt="image" src="https://github.com/user-attachments/assets/1fb28aa3-4221-4902-b225-5bc661657894" />

## result:
Thus, the Java program for Trapping Rain Water II is implemented successfully.
