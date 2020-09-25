# 다익스트라 알고리즘

초기화
1. 거리배열 costs를 전부 INF로 초기화한다.
2. 시작점의 거리를 0으로 지정한다 (A -> A 의 거리는 0이다)
3. 우선순위 큐 pq를 선언한다. (cost에 따라 오름차순으로 정렬되어있어야함)
4. pq에 시작점을 저장한다.

while문 (pq가 빌 때까지)
1. 현재 노드에 pq의 top값을 할당하고 pop
2. 현재 노드에 연결된 간선을 탐색한다.
3. 간선의 도착점까지 cost를 비교한다 (현재 노드를 지나서 가는 경우 cost vs 원래 간선까지의 cost)
4. 현재 노드를 지나가는 경우의 가중치 합계가 더 작으면 
	1. cost를 갱신한다 (costs 배열의 그것을 갱신한다)
	2. pq에 {cost, 도착점}을 push한다.

```cpp
struct edge {
	int end, cost;
};

struct compare {
  bool operator()(edge a, edge b) { return a.cost > b.cost; }
};

vector<vector<edge> > graph;
vector<int> costs;

void dijkstra(int start) {
	// initialize 
	for (int i = 1; i <= V; i++) {
		costs[i] = INF;
	}
	costs[start] = 0;

	// cost, start vertex
	// 기존 priority_queue는 내림차순으로 정렬한다.
    // 따라서 오름차순으로 정렬하기 위해 greater<int>를 사용함
	priority_queue<pair<int, int>, vector<pair<int, int>>, greater<int>> pq;
	pq.push({ 0, start });

	// 노드의 거리 갱신은 V-1 번 만큼 하면 된다. 
	while (!pq.empty()) {
		int now_node = pq.top().second;
		int cost = pq.top().first;
		pq.pop();

		// 현재 노드에서 부터 주변에 있는 얘들의 값을 갱신한다. 
		for (edge current : graph[now_node]) {
			int new_val = costs[now_node] + current.cost;
			int before_val = costs[current.end];

			// 현재 노드로 부터 연결된 엣지의 목적지까지 가는 거리와 기존의 거리를 비교하여, 
			// 새로운 cost가 작으면 값을 갱신하고 pq에 넣는다  
			if (new_val < before_val) {
				int destination = current.end;

				costs[destination] = new_val;
				pq.push({ new_val, destination });
			}
		}
	}
	return;
}
```

pq를 내림차순으로 정렬하는법

```cpp
priority_queue<pair<int,int> ,vector<pair<int,int> >,greater<pair<int,int> > pq;

// 아래 header를 추가해서 compare함수를 만들 수 있다.
#include <functional>	// to use greater<>
greater<> // compare
```
