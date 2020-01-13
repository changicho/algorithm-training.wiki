# 유니온 파인드

```cpp
vector<int> links;

void initialize(){
	for (int i = 1; i <= N; i++) {
		links[i] = i;
	}
}

void unionAdd(int a, int b) {
	int aRoot = find(a);
	int bRoot = find(b);

	// to make link small
	if (a < b) swap(aRoot, bRoot);
	links[aRoot] = bRoot;
}

int find(int index) {
	if (links[index] == index) {
		return index;
	}
	else {
		int p = find(links[index]);
		links[index] = p;

		return links[index];
	}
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