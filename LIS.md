# LIS(Longest Increasing Subsequence)

최장 증가 수열

보통 LIS를 구하는 문제의 답은 한 수열에서 주어지는 LIS의 길이가 답이 된다.

dp[x] : x번째 수를 마지막 원소로 가지는 lis의 길이

시간 복잡도 O(NlogN)

N : O(N)으로 배열을 탐색함

logN : lower_bound로 최적의 자리를 찾음

배열을 순회하면서 벡터의 맨 뒤 원소와 현재 보고있는 수열의 원소를 비교한다.

1. 수열의 원소가 더 클 시 벡터에 push_back해준 뒤 LIS의 크기(답)을 1증가 시킨다.
2. 수열의 원소가 벡터의 맨 뒤 원소보다 작을 경우 lower_bound를 이용하여 최적의 자리를 찾은 뒤 그 자리의 값을 해당 수열의 원소로 교체한다.

[참고](https://jason9319.tistory.com/113)

```cpp
vt.push_back(-INF);
for (int i = 0; i < n; i++) {
    scanf("%d", &x);
    if (vt.back() < x) {
        vt.push_back(x);
           ans++;
    }
    else {
        auto it = lower_bound(vt.begin(), vt.end(), x);
        *it = x;
    }
}
```

## 실제 LIS의 원소

LIS 배열을 구한 후에 마지막 값의 인덱스를 이용해서 역추적한다.

```cpp
stack<int> s;
for (int i = N - 1; i >= 0; i--) {
  if (ans[i].index == idxLis) {
    idxLis--;
    s.push(ans[i].value);
  }
}
```