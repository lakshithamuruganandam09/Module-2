# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
Add Code Here
import math

rows = int(input("Enter the number of rows: "))

for n in range(rows):
  print(" " * (rows - n - 1), end="")
  for k in range(n + 1):
    val = math.comb(n, k)
    print(f"{val} ", end="")
  print()
## Sample Output
<img width="281" height="167" alt="image" src="https://github.com/user-attachments/assets/196b5158-bd4d-43a4-a8e8-a5d374ec4db8" />

## Result
A Python program was written to accept the number of rows from the user and generate Pascal's Triangle using nested loops, leading spaces for alignment, and combinations computed via math.comb(n, k) (matching $C(n, k) = \frac{n!}{k!(n-k)!}$).
