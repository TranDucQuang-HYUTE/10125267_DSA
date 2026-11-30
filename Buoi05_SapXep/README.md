# BÀI TẬP: SẮP XẾP MẢNG

## 1. Xác định Input / Output

- Input: Một mảng số nguyên `nums`, các phần tử có thể giống nhau hoặc khác nhau.
- Output: Mảng sau khi sắp xếp theo thứ tự từ bé đến lớn.

Ví dụ:

Input: `[5, 2, 3, 1]`

Output: `[1, 2, 3, 5]`

## 2. Xác định giải thuật

Bài này em sử dụng thuật toán Heap Sort để sắp xếp mảng.

Ý tưởng của thuật toán là tạo một Max Heap để đưa số lớn nhất lên đầu mảng. Sau đó đổi số lớn nhất với phần tử cuối cùng, rồi tiếp tục sắp xếp các phần tử còn lại.

Lặp lại các bước trên cho đến khi mảng được sắp xếp xong.

Em chọn Heap Sort vì thuật toán có thời gian chạy O(n log n) và không cần tạo thêm mảng phụ, phù hợp với yêu cầu tiết kiệm bộ nhớ.

## 3. Viết mã giả

```text
HeapSort(nums):
    n = số phần tử của mảng

    Tạo Max Heap

    Lặp i từ n-1 về 1:
        Đổi chỗ phần tử đầu và cuối Heap
        Giảm kích thước Heap
        Điều chỉnh lại Max Heap

Heapify(nums, n, i):
    Tìm phần tử lớn nhất trong:
        Nút cha
        Nút con trái
        Nút con phải

    Nếu phần tử lớn nhất không phải nút cha:
        Đổi chỗ hai phần tử
        Tiếp tục điều chỉnh Heap
```

## 4. Demo với mảng 6 phần tử

Cho mảng ban đầu:

`[5, 1, 1, 2, 0, 0]`

Đầu tiên, em tạo Max Heap từ mảng trên.

Sau khi tạo xong:

`[5, 2, 1, 0, 0, 1]`

Tiếp theo, đưa phần tử lớn nhất về cuối mảng và tiếp tục điều chỉnh Heap.

Các bước thực hiện:

- Lần 1: `[2, 1, 1, 0, 0, 5]`
- Lần 2: `[1, 0, 1, 0, 2, 5]`
- Lần 3: `[1, 0, 0, 1, 2, 5]`
- Lần 4: `[0, 0, 1, 1, 2, 5]`
- Lần 5: `[0, 0, 1, 1, 2, 5]`

Kết quả cuối cùng:

`[0, 0, 1, 1, 2, 5]`

Như vậy mảng đã được sắp xếp từ bé đến lớn.

## 5. Viết mã chương trình C#

```csharp
using System;

class Program
{
    // Ham dieu chinh Max Heap
    static void Heapify(int[] a, int n, int i)
    {
        while (true)
        {
            int largest = i;
            int left = 2 * i + 1;
            int right = 2 * i + 2;

            if (left < n && a[left] > a[largest])
                largest = left;

            if (right < n && a[right] > a[largest])
                largest = right;

            if (largest == i)
                break;

            int temp = a[i];
            a[i] = a[largest];
            a[largest] = temp;

            i = largest;
        }
    }

    // Ham sap xep Heap Sort
    static void HeapSort(int[] a)
    {
        int n = a.Length;

        // Tao Max Heap
        for (int i = n / 2 - 1; i >= 0; i--)
        {
            Heapify(a, n, i);
        }

        // Dua phan tu lon nhat ve cuoi
        for (int i = n - 1; i > 0; i--)
        {
            int temp = a[0];
            a[0] = a[i];
            a[i] = temp;

            Heapify(a, i, 0);
        }
    }

    static void Main()
    {
        int[] nums = { 5, 1, 1, 2, 0, 0 };

        Console.WriteLine("Mang ban dau:");
        foreach (int x in nums)
            Console.Write(x + " ");

        HeapSort(nums);

        Console.WriteLine("\nMang sau khi sap xep:");
        foreach (int x in nums)
            Console.Write(x + " ");

        Console.ReadKey();
    }
}
```

Kết quả chạy:

```text
Mang ban dau:
5 1 1 2 0 0

Mang sau khi sap xep:
0 0 1 1 2 5
