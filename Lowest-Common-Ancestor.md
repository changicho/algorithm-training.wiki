# 최소 공통 조상 (Lowest Common Ancestor)

## 관련 문제

[백준.1761.정점들의 거리](https://www.acmicpc.net/problem/1761)

[백준.11438.LCA 2](https://www.acmicpc.net/problem/11438)

## 필요한 자료구조

```cpp
struct Node {
  int to, weight;
};

bool visited[MAX + 1];  // 노드 방문 여부
int depths[MAX + 1];    // 각 노드들의 단계 (루트로부터 깊이)
int distArr[MAX + 1];   // 루트부터 각 노드들 까지의 거리
int parents[MAX + 1][log_2(MAX + 1)];  // 각 단계별 부모의 index
```

## 원리

LCA를 이용하면 각 트리들의 최소 공통 조상을 구할 수 있다.

노드 A와 B의 높이를 맞춰준 뒤, 한단계씩 올라가며 조상을 찾는 방식이다.

이전에 재귀함수를 이용해 각 노드들의 부모를 갱신해야 하는데, 이를 위해서 다음과 같은 배열들이 필요하다.

처음에 재귀 함수를 이용해 각 배열의 값들을 갱신한다.

```cpp
void recursive(Node node, int dist) {
  visited[node.to] = true;
  depths[node.to] = node.weight;
  distArr[node.to] = dist;

  for (Node u : graph[node.to]) {
    if (visited[u.to]) continue;

    recursive({u.to, node.weight + 1}, dist + u.weight);
    parents[u.to][0] = node.to;
  }
}
```

최소 공통 조상을 찾는 법은 다음과 같다.

```cpp
int lowestCommonAncestor(int x, int y) {
  if (depths[x] > depths[y]) swap(x, y);

  // 높이를 맞춰줌
  for (int i = 19; i >= 0; i--) {
    if (depths[y] - depths[x] >= (1 << i)) {
      y = parents[y][i];
    }
  }

  if (x == y) return x;
  for (int i = 19; i >= 0; i--) {
    if (parents[x][i] != parents[y][i]) {
      x = parents[x][i];
      y = parents[y][i];
    }
  }

  return parents[x][0];
}
```