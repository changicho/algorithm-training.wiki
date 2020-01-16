# 유니온 파인드

[참고](https://ghkvud2.tistory.com/80)

## 시간 복잡도

union : O(1) ~ O(N) 보다 약간 큼

find : O(1) ~ O(N) 보다 약간 큼

```cpp
vector<int> links;

void initialize(){
	for (int i = 1; i <= N; i++) {
		links[i] = i;
	}
}

int Find(int index) {
	if (links[index] == index) {
		return index;
	}
	else {
		return links[index] = Find(links[index]);
	}
}

void Union(int a, int b) {
	int aRoot = Find(a);
	int bRoot = Find(b);
	
	// it means there are cycle
	if(aRoot == bRoot) return;

	// to make link small index
	if (a < b) swap(aRoot, bRoot);
	links[aRoot] = bRoot;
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