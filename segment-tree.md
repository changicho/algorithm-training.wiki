# 세그먼트트리

구간의 값들을 미리 계한새놓고, 이분탐색으로 구간의 연산 결과를 빨리 찾아내는 방법

트리의 크기를 만들 때에는 원본 배열의 크기에 4배로 만들어주면됨

```cpp
vector<int> arr(MAX + 1);
vector<int> tree(MAX * 4 + 1);

int compare(int a, int b) {
  // 이부분을 잘 정의하면 됨
}

int init(int start, int end, int node) {
  if (start == end) return tree[node] = start;
  int mid = (start + end) / 2;

  return tree[node] = compare(init(start, mid, node * 2), init(mid + 1, end, node * 2 + 1));
}

int update(int start, int end, int node, int index) {
  if (index < start || index > end || start == end) return tree[node];
  int mid = (start + end) / 2;

  return tree[node] = compare(update(start, mid, node * 2, index), update(mid + 1, end, node * 2 + 1, index));
}

int query(int left, int right, int index, int start, int end) {
  if (right < start || end < left) return 0;
  if (left <= start && end <= right) return tree[index];

  int mid = (start + end) / 2;

  return compare(query(left, right, index * 2, start, mid), query(left, right, index * 2 + 1, mid + 1, end));
}
```