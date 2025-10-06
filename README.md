
---

# Sorting-Algorithms-in-Cpp

## **Aim**

To study different sorting techniques in C++ and implement programs to sort elements of an array.

## **Tools**

* GNU g++ compiler for local compilation
* Any online C++ compiler

---

## **Theory**

Sorting is the process of arranging data in a particular order, usually **ascending or descending**.
Here, we perform sorting in **ascending order**.

Efficient sorting is crucial in programming as it improves search efficiency and simplifies data processing.
Common sorting techniques include **Selection Sort**, **Bubble Sort**, and **Quick Sort**.

### **Selection Sort**

* Repeatedly selects the minimum (or maximum) element from the unsorted portion and swaps it with the first element of the unsorted portion.
* Time Complexity: **O(n²)**
* Simple but inefficient for large arrays.

### **Bubble Sort**

* Repeatedly compares adjacent elements and swaps them if they are in the wrong order, effectively "bubbling" the largest element to the end in each pass.
* Time Complexity: **O(n²)**
* Easy to understand and implement.

### **Quick Sort**

* A **divide-and-conquer** algorithm that selects a **pivot element** and partitions the array such that elements less than the pivot are on one side and elements greater than the pivot are on the other.
* Recursively sorts the partitions.
* Average Time Complexity: **O(n log n)**
* Very efficient and widely used for large datasets.

### **Important Points**

* Selection and Bubble Sort are **simple but inefficient** for large arrays.
* Quick Sort is **fast and efficient** but requires recursion and extra stack space.
* Sorting improves the performance of algorithms like **Binary Search**.

---

## **Program 1: Selection Sort**

### **Logic**

Repeatedly find the minimum element from the unsorted portion of the array and swap it with the first element of the unsorted portion.
Continue until the entire array is sorted.

### **Algorithm**

1. Start
2. Input the size of the array
3. Input array elements
4. For each position in the array, find the minimum element in the unsorted part
5. Swap the minimum element with the first element of the unsorted part
6. Repeat until all elements are sorted
7. Display the sorted array
8. End

---

## **Program 2: Bubble Sort**

### **Logic**

Compare adjacent elements and swap them if they are in the wrong order.
Repeat this process for each element so that the largest elements “bubble” to the end.

### **Algorithm**

1. Start
2. Input the number of elements
3. Input array elements
4. Repeat for each element:

   * Compare adjacent elements
   * Swap if needed
5. Continue passes until the array is sorted
6. Display the sorted array
7. End

---

## **Program 3: Quick Sort**

### **Logic**

Select a **pivot element**, partition the array into two halves — elements less than the pivot on the left, and elements greater than the pivot on the right.
Recursively apply the same logic to both halves until the array is completely sorted.

### **Algorithm**

1. Start
2. Input the number of elements
3. Input array elements
4. Select a pivot element
5. Partition the array around the pivot
6. Recursively sort the left and right partitions
7. Display the sorted array
8. End

---

## **Conclusion**

Sorting is fundamental for organizing data efficiently.

* **Selection Sort** and **Bubble Sort** are simple but inefficient for large arrays.
* **Quick Sort** is highly efficient due to its divide-and-conquer approach.

Understanding these sorting techniques is essential for **algorithm design**, **data organization**, and preparing data for **faster searching algorithms**.
