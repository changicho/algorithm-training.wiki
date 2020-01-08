# heap

## 최대 heap

```cpp
int heap[100001];
int heap_size = 0;

void heap_delete() {
	int parent = 1, left, right;

	heap[1] = 0;

	while (parent <= heap_size) {
		left = parent + 1;
		right = parent + 2;

		if (heap[left] > heap[right]) {
			swap(heap[parent], heap[left]);
			parent = left;
		}else if (heap[left] < heap[right]) {
			swap(heap[parent], heap[right]);
			parent = right;
		}
		else {
			break;
		}
	}
	return;
}

void heap_push(int input) {
	heap_size += 1;
	heap[heap_size] = input;
	
	int current = heap_size, parent;

	while (true) {
		//cout << current << " hello\n";
		if (current == 1) break;

		parent = current / 2;

		if (heap[current] > heap[parent]) {
			swap(heap[parent], heap[current]);
		}
		current = parent;
	}
}

```