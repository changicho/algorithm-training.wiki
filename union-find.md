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

## a와 b가 연결되었는지 검사

```cpp
if (find(a) == find(b)) {
	cout << "YES\n";
}
else {
	cout << "NO\n";
}
```