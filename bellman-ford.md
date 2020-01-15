# 벨만 포드 알고리즘

시간복잡도 : O(VE) 거의 N^2

최단거리를 구하는 것을, 한 점에서만 하는것이 아니라 모든 점에서 한번씩 수행한다.

최단거리를 구하기 위해 V-1번 E개의 모든 간선을 확인한다.

맨 마지막 i에서 최단거리 배열이 갱신된 경우, 그래프는 음의 싸이클을 가지고 있다.

```cpp
struct edge {
  int end, cost;
};

vector<edge> graph;
vector<int> costs;

void bellman_ford(int start_index) {
  // initialize
  for (int i = 1; i <= N; i++) {
    costs[i] = INF;
  }
  costs[start_index] = 0;

  isCycle = false;
  for (int i = 1; i <= N; i++) {
    for (int j = 1; j <= N; j++) {
      // current : 현재 간선
      for (edge current : graph[j]) {
        int new_val = costs[j] + current.cost;
        int before_val = costs[current.end];

        if (costs[j] != INF && before_val > new_val) {
          costs[current.end] = new_val;

          if (i == N) isCycle = true;
        }
      }
    }
  }
}
```