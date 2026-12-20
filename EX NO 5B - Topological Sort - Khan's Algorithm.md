
# EX 5B – Topological Sort using Kahn's Algorithm

## DATE:
20/12/2026

## AIM:
To write a Java program to find a valid execution order of tasks using Topological Sort with Kahn's Algorithm. If cyclic dependencies exist, display that the release cannot be scheduled.

## Algorithm
1. Read the number of tasks `n` and the number of dependencies `m`.
2. Create an adjacency list and an indegree array. For every dependency `(a, b)`, add an edge from `b` to `a` and increment the indegree of `a`.
3. Insert all tasks with indegree zero into a queue.
4. Remove tasks from the queue one by one, add them to the result, and decrease the indegree of their neighbouring tasks. Insert neighbouring tasks whose indegree becomes zero into the queue.
5. If all tasks are processed, print the topological order. Otherwise, print "Release cannot be scheduled" because a cycle exists.

## Program:
```java
/*
Program to implement Topological Sort using Kahn's Algorithm
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int m = sc.nextInt();

        ArrayList<ArrayList<Integer>> adj = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }

        int[] indegree = new int[n];

        for (int i = 0; i < m; i++) {
            int a = sc.nextInt();
            int b = sc.nextInt();

            adj.get(b).add(a);
            indegree[a]++;
        }

        Queue<Integer> queue = new LinkedList<>();

        for (int i = 0; i < n; i++) {
            if (indegree[i] == 0) {
                queue.add(i);
            }
        }

        ArrayList<Integer> result = new ArrayList<>();

        while (!queue.isEmpty()) {
            int task = queue.poll();
            result.add(task);

            for (int next : adj.get(task)) {
                indegree[next]--;

                if (indegree[next] == 0) {
                    queue.add(next);
                }
            }
        }

        if (result.size() == n) {
            for (int task : result) {
                System.out.print(task + " ");
            }
            System.out.println();
        } else {
            System.out.println("Release cannot be scheduled");
        }

        sc.close();
    }
}
```

## Output:
```text
Input:
4
4
1 0
2 0
3 1
3 2

Output:
0 1 2 3
```

**Example with cyclic dependencies:**
```text
Input:
3
3
1 0
2 1
0 2

Output:
Release cannot be scheduled
```

## Result:
The Java program was successfully executed to implement Topological Sort using Kahn's Algorithm. A valid task execution order was displayed when possible, and cyclic dependencies were correctly detected.
