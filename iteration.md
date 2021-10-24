# 반복문, 순회

특이하게 순회 방법에 대해서 설명한다.

## odd, even 순회

```cpp
// index : [0,1,2,3,4,5]
// convert : [1,3,5,0,2,4]

int getNextIdx(int index, int size) {
  return (2 * index + 1) % (size | 1);
}
```

홀수 index부터 순회 후 짝수 index를 순회하는 방법이다.

연관 문제
- [Leetcode. 324. Wiggle Sort II](https://leetcode.com/problems/wiggle-sort-ii/)