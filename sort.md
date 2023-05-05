
时间复杂度
https://blog.csdn.net/weixin_43207025/article/details/114902065

# 1、冒泡排序

void Swap(int *a, int *b) {

    int tmp = *a;
    *a = *b;
    *b = tmp;
}

//每次找到一个最大的放在最后
void BubbleSort(int n, int *a) {             // (1)

    bool swapped;
    int last = n;
    do {
        swapped = false;                     // (2)
        for(int i = 0; i < last - 1; ++i) {  // (3)
            if(a[i] > a[i+1]) {              // (4)
                Swap(&a[i], &a[i+1]);        // (5)
                swapped = true;              // (6)
            }
        }
        --last;
    }while (swapped);
} 

====================================================================================

# 2 选择排序

//选择一个最小的放在i的位置
void selectionSort(int arr[], int n) {

    for (int i = 0; i < n-1; i++) {
        int min_index = i;
        for (int j = i+1; j < n; j++) {
            if (arr[j] < arr[min_index]) {
                min_index = j;
            }
        }
        std::swap(arr[i], arr[min_index]);
    }
}

# 3、插入排序

//划分左右两个序列，左边是排序好的，右边是未排序，不停的把右边最小的值放在左边排序好的序列中
void insertionSort(int arr[], int n) {

    for (int i = 1; i < n; i++) {
        int key = arr[i];
        int j = i - 1;

        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j = j - 1;
        }
        arr[j + 1] = key;
    }
}

# 4、快速排序

从第一个i=0 开始把数组分两部分，大于它的放右边，小于它的放左边，找到i=0的值放的位置，这轮循环结束； 每次找到一个序号放的位置，递归处理即可
public class QuickSort {

    private static void quickSort(int[] array, int low, int high) {

        if (low >= high) {
            return;
        }
        int i = low, j = high, index = array[i]; // 取最左边的数作为基准数
        while (i < j) {
            while (i < j && array[j] >= index) { // 向左寻找第一个小于index的数
                j--;
            }
            if (i < j) {
                array[i++] = array[j]; // 将array[j]填入array[i]，并将i向右移动
            }

            while (i < j && array[i] < index) {// 向右寻找第一个大于index的数
                i++;
            }
            if (i < j) {
                array[j--] = array[i]; // 将array[i]填入array[j]，并将j向左移动
            }
        }

        array[i] = index; // 将基准数填入最后的坑
        quickSort(array, low, i - 1); // 递归调用，分治
        quickSort(array, i + 1, high); // 递归调用，分治
    }
 
    public static void quickSort(int[] array) {
        if (array == null || array.length == 0) {
            return;
        }
        quickSort(array, 0, array.length - 1);
    }
}

# 5 折半查找


int binarySearch(vector<int>& nums, int target) {

    int left = 0, right = nums.size() - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
















