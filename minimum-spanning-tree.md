# 최소 신장 트리 (MST)

## 크루스칼 알고리즘

간선들을 중치가 낮은 순으로 정렬 후, 낮은 간선 순으로 추가한다.

간선을 추가했을 때 사이클이 생기면 추가하지 않는다.

## 간선, 비교함수

```cpp
struct link {
	int from, to, weight;
};

bool compare(link a, link b) {
	return a.weight < b.weight;
}
```

## 크루스칼

```cpp
cycleTable.resize(N + 1);
for (int i = 1; i <= N; i++) {
	cycleTable[i] = i;
}

// 가중치 순으로 간선 정렬
sort(links.begin(), links.end(), compare);

for (link l : links) {
	if (UnionFind(l.from) == UnionFind(l.to)) continue;

	Union(l.from, l.to);
	sum += l.weight;
}
```