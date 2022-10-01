# 세그먼트트리

구간의 값들을 미리 계한새놓고, 이분탐색으로 구간의 연산 결과를 빨리 찾아내는 방법

트리의 크기를 만들 때에는 원본 배열의 크기에 4배로 만들어주면됨

## 구현

### 일반 세그먼트 트리 (update, range_update)

```cpp
template <class T, class O>
struct SegmentTree {
  const int NULL_VALUE = 0;
  int size;
  vector<O> arr;
  vector<T> tree;

  SegmentTree(vector<O> &array) {
    size = array.size();

    arr = array;
    tree.resize(size * 4);

    init(1, 0, size - 1);
  }

  T operation(T x, T y) { return x + y; }

  T init(int node, int start, int end) {
    if (start == end) {
      return tree[node] = arr[start];
    }
    int mid = (start + end) / 2;

    return tree[node] = operation(init(node * 2, start, mid),
                                  init(node * 2 + 1, mid + 1, end));
  }

  void update(int node, int start, int end, int index, T diff) {
    if (index < start || end < index) return;
    if (start == end) {
      tree[node] += diff;
      return;
    }

    int mid = (start + end) / 2;
    update(node * 2, start, mid, index, diff);
    update(node * 2 + 1, mid + 1, end, index, diff);

    tree[node] = operation(tree[node * 2], tree[node * 2 + 1]);
  }

  void update(int index, T diff) { update(1, 0, size - 1, index, diff); }

  void updateValue(int index, T newVal) {
    int diff = newVal - arr[index];
    arr[index] = newVal;
    update(1, 0, size - 1, index, diff);
  }

  void update_range(int node, int start, int end, int left, int right, T diff) {
    if (end < left || right < start) return;
    if (start == end) {
      tree[node] += diff;
      return;
    }

    int mid = (start + end) / 2;
    update_range(node * 2, start, mid, left, right, diff);
    update_range(node * 2 + 1, mid + 1, end, left, right, diff);

    tree[node] = operation(tree[node * 2], tree[node * 2 + 1]);
  }

  void update_range(int left, int right, T diff) {
    update_range(1, 0, size - 1, left, right, diff);
  }

  T query(int node, int start, int end, int left, int right) {
    if (right < start || end < left) return NULL_VALUE;
    if (left <= start && end <= right) return tree[node];

    int mid = (start + end) / 2;
    return operation(query(node * 2, start, mid, left, right),
                     query(node * 2 + 1, mid + 1, end, left, right));
  }

  T query(int left, int right) { return query(1, 0, size - 1, left, right); }
};
```

### lazy propagation segment tree

lazy propagation을 이용해 range를 update하는 메소드 추가

```cpp
struct SegmentTreeLazy {
  int size;
  vector<long long> arr;
  vector<long long> tree;
  vector<long long> lazy;

  SegmentTreeLazy(vector<long long> array) {
    size = array.size();

    arr = array;
    tree.resize(size * 4);
    lazy.resize(size * 4);

    init(1, 0, size - 1);
  }

  long long operation(long long x, long long y) {
    return x + y;
  }

  long long init(int node, int start, int end) {
    if (start == end) return tree[node] = arr[start];
    int mid = (start + end) / 2;

    return tree[node] = operation(init(node * 2, start, mid), init(node * 2 + 1, mid + 1, end));
  }

  void update(int node, int start, int end, int index, long long diff) {
    if (index < start || index > end) return;
    tree[node] = tree[node] + diff;

    if (start != end) {
      update(node * 2, start, (start + end) / 2, index, diff);
      update(node * 2 + 1, (start + end) / 2 + 1, end, index, diff);
    }
  }

  void update(int index, long long diff) {
    update(1, 0, size - 1, index, diff);
  }

  void update_range(int node, int start, int end, int left, int right, long long diff) {
    if (left > end || right < start) return;
    if (start == end) {
      tree[node] += diff;
      return;
    }

    int mid = (start + end) / 2;
    update_range(node * 2, start, mid, left, right, diff);
    update_range(node * 2 + 1, mid + 1, end, left, right, diff);
    tree[node] = operation(tree[node * 2], tree[node * 2 + 1]);
  }

  void update_range(int left, int right, long long diff) {
    update_range(1, 0, size - 1, left, right, diff);
  }

  void update_lazy(int node, int start, int end) {
    if (lazy[node] == 0) return;

    tree[node] += (end - start + 1) * lazy[node];
    if (start != end) {
      lazy[node * 2] += lazy[node];
      lazy[node * 2 + 1] += lazy[node];
    }
    lazy[node] = 0;
  }

  void update_range_lazy(int node, int start, int end, int left, int right, long long diff) {
    update_lazy(node, start, end);

    if (left > end || right < start) return;
    if (left <= start && end <= right) {
      tree[node] += (end - start + 1) * diff;

      if (start != end) {
        lazy[node * 2] += diff;
        lazy[node * 2 + 1] += diff;
      }
      return;
    }

    int mid = (start + end) / 2;
    update_range_lazy(node * 2, start, mid, left, right, diff);
    update_range_lazy(node * 2 + 1, mid + 1, end, left, right, diff);

    tree[node] = operation(tree[node * 2], tree[node * 2 + 1]);
  }

  void update_range_lazy(int left, int right, long long diff) {
    update_range(1, 0, size - 1, left, right, diff);
  }

  long long query(int node, int start, int end, int left, int right) {
    if (right < start || end < left) return 0;
    if (left <= start && end <= right) return tree[node];

    int mid = (start + end) / 2;
    return operation(query(node * 2, start, mid, left, right), query(node * 2 + 1, mid + 1, end, left, right));
  }

  long long query(int left, int right) {
    return query(1, 0, size - 1, left, right);
  }
};
```

## 사용

초기화

```cpp
SegmentTree segment(array);
```

검색

```cpp
segment.query(left, right);
```

특정 index 값 업데이트

```cpp
segment.update(index, diff);
```

특정 range 값 업데이트

```cpp
segment.update_range(left, right, diff);
// lazy propergation을 이용
segment.update_range_lazy(left, right, diff);
```