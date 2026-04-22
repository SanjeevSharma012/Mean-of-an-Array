# Find Mean of an Array in Java

## 📌 Problem Statement
Given an array of integers, calculate and return the **mean (average)** of the elements.

---

## 💡 Approach
1. Initialize a variable to store the sum of all elements.
2. Traverse the array and add each element to the sum.
3. Divide the total sum by the number of elements in the array.
4. Return the result.

---

## 🧾 Code

```java
class Solution {
    public static int findMean(int[] arr) {
        int count = 0;
        int result = 0;

        for (int i = 0; i < arr.length; i++) {
            count += arr[i];
        }

        result = count / arr.length;
        return result;
    }
}
📥 Input
An integer array arr[]
📤 Output
Integer representing the mean of array elements
🧪 Example
Input
arr = [1, 2, 3, 4, 5]
Output
3
⚠️ Note
This implementation returns an integer mean, so decimal values are truncated.
To get a precise mean, you can use double instead of int.
✍️ Author

Sanjeev Sharma
