# 벨만 포드 알고리즘

```cpp
struct edge {
  int end, cost;
};

vector<edge> graph;
vector<int> costs;

// initialize
for (int i = 1; i <= N; i++) {
  costs[i] = INF;
}
costs[start] = 0;

bool isCycle = false;
for (int i = 1; i <= N; i++) {
  for (int j = 1; j <= N; j++) {
    for (edge next : graph[j]) {
      if (costs[j] != INF && costs[next.end] > next.cost + costs[j]) {
        costs[next.end] = next.cost + costs[j];

        if (i == N) isCycle = true;
      }
    }
  }
}
```