# 유니온 파인드

## 시간 복잡도

find : O(logN)

union : O(logN)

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
		int p = Find(links[index]);
		links[index] = p;

		return links[index];
	}
}

void Union(int a, int b) {
	int aRoot = Find(a);
	int bRoot = Find(b);

	// to make link small
	if (a < b) swap(aRoot, bRoot);
	links[aRoot] = bRoot;
}
```

function 이름을 union으로 할 경우 에러가 발생하는 것에 유의하자

## a와 b가 연결되었는지 검사

```cpp
if (find(a) == find(b)) {
	cout << "YES\n";
}
else {
	cout << "NO\n";
}
```