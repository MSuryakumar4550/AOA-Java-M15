
# EX 5E – Minimum Spanning Tree using Boruvka's Algorithm

## DATE:
20/12/2026

## AIM:
To write a Java program to find the Minimum Spanning Tree (MST) of a weighted undirected graph using Boruvka's Algorithm.

<img width="292" height="235" alt="image" src="https://github.com/user-attachments/assets/f46acb55-5ef0-48b6-87b4-b52cdfe74516" />


## Algorithm
1. Read the number of vertices and edges, along with the source, destination, and weight of each edge.
2. Initially, consider every vertex as a separate component.
3. Find the minimum-weight outgoing edge for each component.
4. Add the selected edges to the MST and merge their connected components using the Disjoint Set Union (DSU) technique.
5. Repeat until all vertices belong to one component. Display the selected MST edges and their total weight. If the graph is disconnected, report that an MST does not exist.

## Program:
```java
/*
Program to find Minimum Spanning Tree using Boruvka's Algorithm
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.*;

public class Main {

    static class Edge {
        int src, dest, weight;

        Edge(int src, int dest, int weight) {
            this.src = src;
            this.dest = dest;
            this.weight = weight;
        }
    }

    static int[] parent, rank;

    static int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }

    static boolean union(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);

        if (rootX == rootY) {
            return false;
        }

        if (rank[rootX] < rank[rootY]) {
            parent[rootX] = rootY;
        } else if (rank[rootX] > rank[rootY]) {
            parent[rootY] = rootX;
        } else {
            parent[rootY] = rootX;
            rank[rootX]++;
        }

        return true;
    }

    static void boruvka(int vertices, ArrayList<Edge> edges) {

        parent = new int[vertices];
        rank = new int[vertices];

        for (int i = 0; i < vertices; i++) {
            parent[i] = i;
        }

        int components = vertices;
        int totalWeight = 0;

        ArrayList<Edge> mst = new ArrayList<>();

        while (components > 1) {

            Edge[] cheapest = new Edge[vertices];

            for (Edge edge : edges) {
                int set1 = find(edge.src);
                int set2 = find(edge.dest);

                if (set1 == set2) {
                    continue;
                }

                if (cheapest[set1] == null ||
                    edge.weight < cheapest[set1].weight) {
                    cheapest[set1] = edge;
                }

                if (cheapest[set2] == null ||
                    edge.weight < cheapest[set2].weight) {
                    cheapest[set2] = edge;
                }
            }

            boolean merged = false;

            for (int i = 0; i < vertices; i++) {
                Edge edge = cheapest[i];

                if (edge != null && union(edge.src, edge.dest)) {
                    mst.add(edge);
                    totalWeight += edge.weight;
                    components--;
                    merged = true;
                }
            }

            if (!merged) {
                System.out.println("MST does not exist");
                return;
            }
        }

        System.out.println("Edges in Minimum Spanning Tree:");

        for (Edge edge : mst) {
            System.out.println(
                edge.src + " - " + edge.dest + " : " + edge.weight
            );
        }

        System.out.println("Total Weight of MST: " + totalWeight);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int vertices = sc.nextInt();
        int e = sc.nextInt();

        ArrayList<Edge> edges = new ArrayList<>();

        for (int i = 0; i < e; i++) {
            int src = sc.nextInt();
            int dest = sc.nextInt();
            int weight = sc.nextInt();

            edges.add(new Edge(src, dest, weight));
        }

        boruvka(vertices, edges);

        sc.close();
    }
}
```

## Output:
```text
Input:
4 5
0 1 10
0 2 6
0 3 5
1 3 15
2 3 4

Output:
Edges in Minimum Spanning Tree:
0 - 3 : 5
2 - 3 : 4
0 - 1 : 10
Total Weight of MST: 19
```

## Result:
The Java program was successfully executed to find the Minimum Spanning Tree using Boruvka's Algorithm, and the expected MST and its total weight were verified.
