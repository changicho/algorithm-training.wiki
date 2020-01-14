# 위상정렬

시간 복잡도 : O(V+E)

```cpp
int n, inDegree[MAX];
vector<vector<int> > graph;

void topology_sort() {
	queue<int> q;

	// 진입 차수가 0인 노드를 큐에 삽입합니다. 
	for(int i = 1; i <= n; i++) {
		if(inDegree[i] == 0) q.push(i);
	}

	// 정렬이 완전히 수행되려면 정확히 n개의 노드를 방문합니다. 
	for(int i = 1; i <= n; i++) {
		// n개를 방문하기 전에 큐가 비어버리면 사이클이 발생한 것입니다. 
		if(q.empty()) {
			printf("사이클이 발생했습니다.");
			return;
		}

		int current = q.front();
		q.pop();
		
		for(int next : graph[current]){
			inDegree[next] --;
			// 새롭게 진입차수가 0이 된 정점을 큐에 삽입합니다. 
			if(inDegree[next] == 0)
				q.push(next);
		}
	}
	return
}
```