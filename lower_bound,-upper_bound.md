# lower_bound, upper_bound

## lower_bound

찾는 숫자 이상이 처음나오는 index

```cpp
int lower_bound(vector<int>& nums, int target) {
  int left = 0;
  int right = nums.size();

  while (left < right) {
    int mid = (left + right) / 2;
    if (nums[mid] < target) {
      left = mid + 1;
    } else {
      right = mid;
    }
  }

  return right;
}
```

## upper_bound

찾는 숫자 초과가 처음 나오는 index

```cpp
int upper_bound(vector<int>& nums, int target) {
  int left = 0;
  int right = nums.size();

  while (left < right) {
    int mid = (left + right) / 2;
    if (nums[mid] <= target) {
      left = mid + 1;
    } else {
      right = mid;
    }
  }

  return right;
}
```