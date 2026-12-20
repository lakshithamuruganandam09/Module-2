## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
Add code Here
<img width="407" height="347" alt="image" src="https://github.com/user-attachments/assets/5deeaf16-399c-4de2-9a94-d57f4657f771" />

## Output
<img width="287" height="98" alt="image" src="https://github.com/user-attachments/assets/f818d455-96fa-432e-bdc7-2740ff5835ee" />

## Result
A Python program was written using a while loop to reverse the digits of num (stored in temp) into rev using rev = (10 * rev) + temp % 10 and temp = temp // 10, then compared rev with num to determine that 121 is a palindrome.
