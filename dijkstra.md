# 다익스트라 알고리즘

```cpp
struct edge {
	int end, cost;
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
	// 인접한 노드들을 방문할 때 비용이 최소인 노드부터 방문하므로 우선순위 큐에 비용을 음수 처리
	priority_queue< pair<int, int> > pq;
	pq.push({ 0, start });

	// 노드의 거리 갱신은 V-1 번 만큼 하면 된다. 
	while (!pq.empty()) {
		int now_node = pq.top().second;
		int cost = -pq.top().first;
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
				pq.push({ -new_val, destination });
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
