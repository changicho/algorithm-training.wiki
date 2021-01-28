# 위상정렬

시간 복잡도 : O(V+E)

위상 정렬은 순서가 정해져있는 작업 차례로 수행해야 할 때, 그 순서를 결정해주는 알고리즘이다.

```cpp
vector<vector<int> > graph;
vector<int> inDegree; // index 노드에서 갈 수 있는 노드의 개수
vector<int> result; // 정점을 방문하는 순서

// 진입 차수가 0인 노드를 큐에 삽입합니다
queue<int> q;
for (int node = 1; node <= N; node++) {
  if (inDegree[node] == 0) {
    q.push(node);
  }
}

// 정렬이 완전히 수행되려면 N개의 노드를 전부 방문합니다
for(int node = 1; node <= N; node++) {
  if(q.empty()) {
    // n개를 방문하기 전에 큐가 비어버리면 사이클이 발생한 것
    // (이전에 진입차수가 0인 정점이 없었다는 의미이므로)
    break;
  }

  int cur = q.front();
  q.pop();
  result[node] = cur;

  for(int next : graph[cur]) {
    inDegree[next]--;

    // 새롭게 진입차수가 0이 된 정점을 큐에 삽입합니다
    if(inDegree[next] == 0) {
      q.push(next);
    }
  }
}
```