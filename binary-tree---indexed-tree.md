# 이진 트리 - 인덱스 트리

세그먼트 트리라고도 불리며, 구간 합을 구할 때 사용한다.

문제에 따라 update, query, makeTree가 달라짐에 유의하자.

## 자료구조

```cpp
vector<long long> tree;

// N 가지의 경우가 있을 때 (N개 만큼 배열의 수가 존재하는 경우)
int height = (int)ceil(log2(N));
int treeSize = 1 << (height + 1);
tree.resize(treeSize);
```

## 사용 함수

```cpp
void update(int node, int left, int right, int targetIndex, long long diff) {
	// if it is out of range, return
	if (targetIndex < left || right < targetIndex) {
		return;
	}

	tree[node] += diff;
	// if it is reef node (end)
	if (left == right) return;

	int mid = (left + right) / 2;
	update(node * 2, left, mid, targetIndex, diff);
	update(node * 2 + 1, mid + 1, right, targetIndex, diff);
}

long long query(int node, int left, int right, int targetL, int targetR) {
	// if it is out of range, return
	if (targetR < left || right < targetL) {
		return 0;
	}
	// if it is exact range, return it
	else if (targetL <= left && right <= targetR) {
		return tree[node];
	}
	// if it is combined with usefull & useless range
	else {
		int mid = (left + right) / 2;
		return query(node * 2, left, mid, targetL, targetR) + query(node * 2 + 1, mid + 1, right, targetL, targetR);
	}
}

long long makeTree(int left, int right, int node_index) {
	if (left == right) {
		return tree[node_index] = nums[left];
	}

	int mid = (left + right) / 2;

	tree[node_index] += makeTree(left, mid, node_index * 2);
	tree[node_index] += makeTree(mid + 1, right, node_index * 2 + 1);

	return tree[node_index];
}
```