# 플로이드 워셜

시간 복잡도 : O(V^3) (V : 정점의 개수)

V가 크면 사용하지 못함에 주의하자

특징
- 단 방향 그래프
- 어떤 특정 정점을 거쳤을 때의 경로가 최단이라면 table을 update한다.
- 이전에 구했던 최단 경로를 통해 새로운 최단 경로를 찾는 방식으로 진행된다.

[참고](https://dongdd.tistory.com/107)

```cpp
// costs[from][to]
int costs[MAX_SIZE][MAX_SIZE];

void floyd_warshall() {
  for (int i = 1; i <= N; i++) {
    for (int j = 1; j <= N; j++) {
      for (int k = 1; k <= N; k++) {
        if (costs[j][i] != INF && costs[i][k] != INF) {
          costs[j][k] = min(costs[j][k], costs[j][i] + costs[i][k]);
        }
      }
    }
  }

  // set self distance is 0;
  for (int i = 1; i <= N; i++) {
    costs[i][i] = 0;
  }
  return;
}
```