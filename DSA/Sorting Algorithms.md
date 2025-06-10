# Merge Sort
- It is a sorting algorithm that follows the divide and conquer approach.
- It works by recursively splitting an array into smaller subarrays until each subarray contains a single element or is empty.
- Then, it merges those subarrays together in a sorted order.
- In simpler terms, the process of merge sort includes dividing an array into two halves, sort each half, and then merging the sorted halves back together.

**Visualization:**
![[sorting_algorithms_mergeSort.jpg | center]]
**Working of Merge sort:**
- It is a stable sorting algorithm. This means that the order in which the sorted elements appear in the sorted array remains same as their original appearance, if there is more than one similar elements in the array.
- It follows the divide and conquer approach.
- **Divide:** Divide the list or array recursively into two halves until it can not be divided any more.
- **Conquer:** Each subarray is sorted individually using the merge sort algorithm.
- **Merge:** The sorted sub-arrays are merged back together in sorted order. The process continues util all the elements from the subarrays have been merged.

**Code:**
```java
public class _01_mergeSort {

  public static void merge(int[] arr, int left, int mid, int right) {
    int[] temp = new int[right - left + 1];
    // Iterators
    int i = left; // for left part
    int j = mid + 1; // for right part
    int k = 0; // for temp arr

    // Merge the sorted halves in the temporary array
    while(i <= mid && j <= right) {
      if(arr[i] < arr[j]) {
        temp[k] = arr[i];
        i++;
      }
      else {
        temp[k] = arr[j];
        j++;
      }
      k++;
    }

    // Copy the remaining elements of the first half in temp
    while(i <= mid) {
      temp[k++] = arr[i++];
    }
    // Copy the remaining elemetns of the second half in temp
    while(j <= right) {
      temp[k++] = arr[j++];
    }

    // Copy the temp array in the original array
    for(k = 0, i = left; k < temp.length; k++, i++) {
      arr[i] = temp[k];
    }
  }

  public static void mergeSort(int[] arr, int left, int right) {
    // Base case
    if(left >= right) {
      return;
    }
    // Calculate middle index
    int mid = left + (right - left) / 2;
    // sort left part of the array
    mergeSort(arr, left, mid);
    //  sort right part of the array
    mergeSort(arr, mid + 1, right);
    // merge the sorted halves
    merge(arr, left, mid, right);
  }

  public static void main(String[] args) {
    int[] arr = {6, 3, 9, 5, 2, 8};
    mergeSort(arr, 0, arr.length - 1);
    for(int num : arr) {
      System.out.print(num + " ");
    }
  }
}
```
## Complexity Analysis
**Time Complexity:**
- *Best Case:* O(n log n), when the array is already sorted or nearly sorted.
- *Average Case:* O(n log n), when the array is randomly sorted.
- *Worst Case:* O(n log n), when the array is sorted in reverse order.

**Space Complexity(Auxiliary):** O(n), since additional space is required for the temporary array during merging.
## Advantages
- **Stability:** Merge sort is a stable sorting algorithm, which means it maintains the relative order of the elements in the input array.
- **Guaranteed worst-case performance:** Merge sort has a worst case time complexity of O(n log n), which means it will preform well even on large dataset.
- **Naturally Parallel:** We independently merge the subarrays that makes it suitable for parallel processing.
## Disadvantages
- **Space Complexity:** Merge sort requires additional auxiliary space to store the merged sub-arrays during the sorting process. This also means that merge sort is not an in-place sorting algorithms due to its requirement off additional space.
- Merge sort is generally slower than quick sort as quick sort is more cache friendly since it works in-place.
# Quick Sort
- It is a sorting algorithm based on divide and conquer paradigm.
- It picks an element from the array as a pivot and partitions the given array around the pivot by placing the pivot in its correct position in the sorted array.

**Working of the quick sort:**
1. **Choose a pivot:** Choose an element from the array as a pivot. The choice of pivot can be first element, last element, median element, or random.
2. **Partition the array:** Partition the array around the pivot and rearrange the elements within the array so that the elements smaller than the pivot are on the left of the pivot and elements greater than the pivot are on the right side of the pivot. This brings the pivot at its correct position.
3. **Recursive call:** Recursively apply the same process to the right and left of the sub arrays.
4. **Base case:** The recursion stops when there is only a single element left in the array as a single element is considered sorted.

**Visualization:**
![[sorting_algorithms_quickSort.png | center]]
## Complexity Analysis
**Time Complexity:**
1. **Best Case:** O(n log n)
2. **Average Case:** O(n log n)
3. **Worst Case:** O(n^2), it occurs when pivot is always the smallest or largest element.
## Code
```java
public class _02_quickSort {
  public static void quickSort(int[] arr, int left, int right) {
    // Base case
    if(left >= right) {
      return;
    }
    
    // Choose a pivot
    int pivot = arr[right];

    // Perform partition around the pivot
    int i = left - 1;
    for(int j = left; j <= right; j++) {
      if(arr[j] < pivot) {
        i++;
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
      }
    }

    // Bring the pivot to the correct position
    i++;
    arr[right] = arr[i];
    arr[i] = pivot;

    // Perform quick sort of left partition
    quickSort(arr, left, i - 1);
    // Perform quick sort on right portion
    quickSort(arr, i + 1, right);
  }

  public static void main(String[] args) {
    int[] arr = {6, 3, 9, 8, 2, 5, -5};
    quickSort(arr, 0, arr.length - 1);
    for(int num : arr) {
      System.out.print(num + " ");
    }
  }
}
```