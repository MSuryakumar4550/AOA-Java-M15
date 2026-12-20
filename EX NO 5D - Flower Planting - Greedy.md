
# EX 5D – Flower Planting using Greedy Algorithm

## DATE:
20/12/2026

## AIM:
To write a Java program to assign one of four flower types to each garden such that no two connected gardens have the same flower type.

<img width="177" height="292" alt="image" src="https://github.com/user-attachments/assets/26f9a147-a6aa-404a-80c8-11f738954fe4" />


## Algorithm
1. Read the number of gardens `n` and the number of paths `m`.
2. Create an adjacency list to represent the bidirectional connections between gardens.
3. Initialize an answer array with zeros, where each position represents the flower type of a garden.
4. Traverse each garden and mark the flower types already used by its neighboring gardens. Assign the smallest available flower type from 1 to 4.
5. Display the flower type assigned to each garden.

## Program:
```java
/*
Program to solve Flower Planting using Greedy Algorithm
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

        for (int i = 0; i <= n; i++) {
            adj.add(new ArrayList<>());
        }

        for (int i = 0; i < m; i++) {
            int x = sc.nextInt();
            int y = sc.nextInt();

            adj.get(x).add(y);
            adj.get(y).add(x);
        }

        int[] answer = new int[n + 1];

        for (int i = 1; i <= n; i++) {

            boolean[] used = new boolean[5];

            for (int neighbor : adj.get(i)) {
                used[answer[neighbor]] = true;
            }

            for (int flower = 1; flower <= 4; flower++) {
                if (!used[flower]) {
                    answer[i] = flower;
                    break;
                }
            }
        }

        for (int i = 1; i <= n; i++) {
            System.out.print(answer[i] + " ");
        }

        System.out.println();

        sc.close();
    }
}
```

## Output:
```text
Input:
3
3
1 2
2 3
3 1

Output:
1 2 3
```

## Result:
The Java program was successfully executed to implement the Flower Planting problem using the Greedy Algorithm, and a valid flower assignment was verified.
