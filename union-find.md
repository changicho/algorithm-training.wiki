# 유니온 파인드

[참고](https://ghkvud2.tistory.com/80)

## 시간 복잡도

find(x)

- 트리의 높이와 시간 복잡도가 동일하다.
- 최악의 경우 O(N - 1)이다.

union(x, y)

- find 연산이 전체 수행시간을 지배한다.
- 즉, 최악의 경우 O(N - 1)이다.

union의 경우 O(a(N)) 이고, a는 애커만 상수이다. 따라서 거의 상수라고 봐도 무방하다.

## 구현

```cpp
struct DisjointSet {
  vector<int> parents;
  vector<int> ranks;

  DisjointSet(int size) {
    parents.resize(size);
    ranks.resize(size);

    for (int i = 0; i < size; i++) {
      parents[i] = i;
      ranks[i] = 1;
    }
  }

  int find(int index) {
    if (parents[index] == index) return index;

    return parents[index] = find(parents[index]);
  }

  void union(int first, int second) {
    if (first > second) swap(first, second);

    first = find(first);
    second = find(second);

    if (first == second) return;
    if (levels[first] < levels[second]) swap(first, second);

    parents[second] = first;
    if (levels[first] == levels[second]) levels[second]++;
  }
};
```

c에서 union을 예약어로 사용하고 있음에 주의한다.

## a와 b가 연결되었는지 검사

```cpp
if (find(a) == find(b)) {
	cout << "YES\n";
}
else {
	cout << "NO\n";
}
```