# lower_bound, upper_bound

## lower_bound

찾는 숫자 이상이 처음나오는 index

```cpp
int mylower_bound(int * arr, int n, int key){
    int start = 0;
    int end = n;
 
    int mid = n;
    while(end - start >0){
        mid = (start+end)/2;
 
        if(arr[mid] < key){ //key 값이 중앙 값보다 크면
            start = mid + 1;//mid 보다 오른쪽으로
        }else{  //key 값이 중앙값보다 작거나 같으면
            end = mid;  //mid 포함 왼쪽 (포함하는 이유는 key값과 같은게 없을 때 큰수중 가장 작은값을 위해)
        }
    }
    return end+ 1;
}
```

## upper_bound

찾는 숫자 초과가 처음 나오는 index

```cpp
int myupper_bound(int *arr, int n, int key){
    int start = 0;
    int end = n;
    int mid;
 
    while(end - start > 0){
        mid = (start+end)/2;
 
        if(arr[mid] <= key){    //lower_bound와 다른 점은 여기 '=' 하나
            start = mid + 1;
        }else{
            end = mid;
        }
 
    }
 
    return end +1;
}
```