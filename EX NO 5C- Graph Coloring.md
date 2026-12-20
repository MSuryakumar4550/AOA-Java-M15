
# EX 5C – Graph Coloring using Backtracking

## DATE:
20/12/2026

## AIM:
To write a Java program to determine whether an undirected graph can be colored using at most M colors such that no two adjacent vertices have the same color.

## Algorithm
1. Read the number of vertices `N`, available colors `M`, and number of edges `E`.
2. Create an adjacency matrix to represent the undirected graph.
3. Assign a color to each vertex starting from the first vertex.
4. Before assigning a color, check whether any adjacent vertex already has the same color. If safe, assign the color and recursively process the next vertex.
5. If all vertices are successfully colored, print "YES". Otherwise, backtrack and try other colors. If no valid coloring exists, print "NO".

## Program:
```java
/*
Program to implement Graph Coloring using Backtracking
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    static int[][] graph;
    static int[] color;
    static int n, m;

    static boolean isSafe(int vertex, int c) {
        for (int i = 0; i < n; i++) {
            if (graph[vertex][i] == 1 && color[i] == c) {
                return false;
            }
        }
        return true;
    }

    static boolean graphColoring(int vertex) {
        if (vertex == n) {
            return true;
        }

        for (int c = 1; c <= m; c++) {
            if (isSafe(vertex, c)) {
                color[vertex] = c;

                if (graphColoring(vertex + 1)) {
                    return true;
                }

                color[vertex] = 0;
            }
        }

        return false;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        n = sc.nextInt();
        m = sc.nextInt();

        int e = sc.nextInt();

        graph = new int[n][n];
        color = new int[n];

        for (int i = 0; i < e; i++) {
            int u = sc.nextInt();
            int v = sc.nextInt();

            graph[u][v] = 1;
            graph[v][u] = 1;
        }

        if (graphColoring(0)) {
            System.out.println("YES");
        } else {
            System.out.println("NO");
        }

        sc.close();
    }
}
```

## Output:
```text
Input:
4 3
5
0 1
0 2
1 2
1 3
2 3

Output:
YES
```

**Example 2 – Not possible:**
```text
Input:
3 2
3
0 1
1 2
2 0

Output:
NO
```

## Result:
The Java program was successfully executed to implement Graph Coloring using Backtracking. It correctly determined whether the graph could be colored using at most M colors without assigning the same color to adjacent vertices.
