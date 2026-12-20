
# EX 5A – 0/1 Knapsack Problem using Branch and Bound

## DATE:
20/12/2026

## AIM:
To write a Java program to solve the 0/1 Knapsack problem using the Branch and Bound approach by selecting a subset of startups within the given budget to maximize the total profit.

## Algorithm
1. Read the number of startups, total budget, costs, and profits from the user.
2. Calculate the profit-to-cost ratio for each startup and sort the startups in descending order of this ratio.
3. Create a priority queue to store nodes based on their upper bound, starting with the root node.
4. For each node, generate two branches: include the next startup or exclude it. Calculate the total cost, profit, and fractional-knapsack upper bound for each branch.
5. Expand only nodes whose upper bound is greater than the current maximum profit. Finally, display the maximum profit obtained.

## Program:
```java
/*
Program to solve the 0/1 Knapsack Problem using Branch and Bound
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.*;

public class Main {

    static class Item {
        int cost, profit;
        double ratio;

        Item(int cost, int profit) {
            this.cost = cost;
            this.profit = profit;
            this.ratio = (double) profit / cost;
        }
    }

    static class Node {
        int level, cost, profit;
        double bound;

        Node(int level, int cost, int profit) {
            this.level = level;
            this.cost = cost;
            this.profit = profit;
        }
    }

    static Item[] items;
    static int n, budget;

    static double calculateBound(Node node) {
        if (node.cost >= budget) {
            return node.profit;
        }

        double bound = node.profit;
        int totalCost = node.cost;
        int j = node.level + 1;

        while (j < n && totalCost + items[j].cost <= budget) {
            totalCost += items[j].cost;
            bound += items[j].profit;
            j++;
        }

        if (j < n) {
            bound += (budget - totalCost) * items[j].ratio;
        }

        return bound;
    }

    static int solveKnapsack() {
        Arrays.sort(items, (a, b) ->
            Double.compare(b.ratio, a.ratio)
        );

        PriorityQueue<Node> pq = new PriorityQueue<>(
            (a, b) -> Double.compare(b.bound, a.bound)
        );

        Node root = new Node(-1, 0, 0);
        root.bound = calculateBound(root);
        pq.add(root);

        int maxProfit = 0;

        while (!pq.isEmpty()) {
            Node current = pq.poll();

            if (current.bound <= maxProfit) {
                continue;
            }

            int next = current.level + 1;

            if (next >= n) {
                continue;
            }

            // Branch 1: Include the next item
            Node include = new Node(
                next,
                current.cost + items[next].cost,
                current.profit + items[next].profit
            );

            if (include.cost <= budget) {
                maxProfit = Math.max(maxProfit, include.profit);

                include.bound = calculateBound(include);

                if (include.bound > maxProfit) {
                    pq.add(include);
                }
            }

            // Branch 2: Exclude the next item
            Node exclude = new Node(
                next,
                current.cost,
                current.profit
            );

            exclude.bound = calculateBound(exclude);

            if (exclude.bound > maxProfit) {
                pq.add(exclude);
            }
        }

        return maxProfit;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        n = sc.nextInt();
        budget = sc.nextInt();

        items = new Item[n];

        int[] costs = new int[n];
        int[] profits = new int[n];

        for (int i = 0; i < n; i++) {
            costs[i] = sc.nextInt();
        }

        for (int i = 0; i < n; i++) {
            profits[i] = sc.nextInt();
        }

        for (int i = 0; i < n; i++) {
            items[i] = new Item(costs[i], profits[i]);
        }

        System.out.println(solveKnapsack());

        sc.close();
    }
}
```

## Output:
```text
Input:
4
7
2 3 4 5
10 5 7 8

Output:
17
```

## Result:
The Java program was successfully executed to solve the 0/1 Knapsack problem using the Branch and Bound approach, and the expected maximum profit was verified.
