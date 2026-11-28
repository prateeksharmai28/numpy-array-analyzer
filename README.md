# FPL19: NumPy Array Analyzer

Python program that reads `n` integers and creates a NumPy array. It prints:
- Maximum, minimum and mean
- Elements at indices 1, 3, 5, ... using slicing (`arr[1::2]`)
- The array after adding 5 to every element (vectorized, no loop)
- The mean with exactly two decimal places

## How to run

```
pip install numpy
python analyzer.py
```

Input format: first line is `n` (2 ≤ n ≤ 100), second line has `n` space-separated integers.

## Sample 1

Input:
5

1 2 3 4 5


Output:
Maximum: 5
Minimum: 1
Mean: 3.0
Elements at indices 1, 3, 5, ...: [2 4]
Array after adding 5: [ 6  7  8  9 10]
Mean (2 decimal places): 3.00


## Sample 2 (negatives and zero)

Input:
6
-3 0 4 -8 10 2

Output:
Maximum: 10
Minimum: -8
Mean: 0.8333333333333334
Elements at indices 1, 3, 5, ...: [ 0 -8  2]
Array after adding 5: [ 2  5  9 -3 15  7]
Mean (2 decimal places): 0.83


## Sample 3

Input:
4
10 20 30 45

Output:
Maximum: 45
Minimum: 10
Mean: 26.25
Elements at indices 1, 3, 5, ...: [20 45]
Array after adding 5: [15 25 35 50]
Mean (2 decimal places): 26.25
