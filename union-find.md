# 유니온 파인드

[참고](https://ghkvud2.tistory.com/80)

## 시간 복잡도

- find : O(logN)
- union : 거의 상수

union의 경우 O(a(N)) 이고, a는 애커만 상수이다. 따라서 거의 상수라고 봐도 무방하다.

## 구현

```cpp
vector<int> links;	// 연결관계
vector<int> level;	// 루트 노드인 경우, 연결된 자식들의 수

void initialize(){
	for (int i = 1; i <= N; i++) {
		links[i] = i;
	}
}
```

```cpp
int union_find(int index) {
  if (links[index] == index) {
    return index;
  }
  return links[index] = union_find(links[index]);
}
```

```cpp
void union_merge(int first, int second) {
  // 입력받은 인자의 순서를 고려하지 않기 위해
  // 하나의 기준을 적용
  if (first > second) {
    swap(first, second);
  }

  first = union_find(first);
  second = union_find(second);

  // 두 루트 노드가 같은경우는 merge할 필요 없음
  if (first == second) {
    return;
  }

  // level은 각 루트 노드의 자식 노드의 개수 나타낸다.
  // 자식 노드의 개수가 큰 루트에 다른 루트를 연결하기 위함이다.
  if (level[first] < level[second]) {
    swap(first, second);
  }

  // 한쪽의 루트를 다른 루트로 변경한다.
  links[second] = first;
  level[first] += level[second];
  level[second] = 0;
}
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