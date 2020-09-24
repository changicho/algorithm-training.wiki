# 세그먼트트리

구간의 값들을 미리 계한새놓고, 이분탐색으로 구간의 연산 결과를 빨리 찾아내는 방법

트리의 크기를 만들 때에는 원본 배열의 크기에 4배로 만들어주면됨

## 구현

```cpp
struct SegmentTree {
  int size;
  vector<int> arr;
  vector<int> tree;

  SegmentTree(vector<int> array) {
    size = array.size();

    arr = array;
    tree.resize(size * 4);

    init(0, size - 1, 1);
  }

  int compare(int x, int y) {
    // 구현하면됨
  }

  int init(int start, int end, int node) {
    if (start == end) return tree[node] = start; // 이부분 구현해야함
    int mid = (start + end) / 2;

    return tree[node] = compare(init(start, mid, node * 2), init(mid + 1, end, node * 2 + 1));
  }

  int update(int start, int end, int node, int index) {
    if (index < start || index > end) return tree[node];
    if (start == end) return tree[node] = arr[index]; // start == end 일 때 업데이트 업데이트해야함

    int mid = (start + end) / 2;

    return tree[node] = compare(update(start, mid, node * 2, index), update(mid + 1, end, node * 2 + 1, index));
  }

  void update(int index, int value) {
    arr[index] = value;
    update(0, size - 1, 1, index);
  }

  int query(int left, int right, int node, int start, int end) {
    if (right < start || end < left) return 0;
    if (left <= start && end <= right) return tree[node];

    int mid = (start + end) / 2;

    return compare(query(left, right, node * 2, start, mid), query(left, right, node * 2 + 1, mid + 1, end));
  }

  int query(int left, int right) {
    return query(left, right, 1, 0, size - 1);
  }
};
```

## 사용

초기화

```cpp
SegmentTree segment(array); //
```

검색

```cpp
// 모든 구간에서 검색
segment.query(0, N - 1, 1, 0, N - 1)

// 특정 구간에서 검색 (start ~ end)
segment.query(start, end, 1, 0, N - 1)
```