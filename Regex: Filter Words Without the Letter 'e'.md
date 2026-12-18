# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="1265" height="295" alt="Screenshot 2026-12-18 134642" src="https://github.com/user-attachments/assets/c8a0e467-5a86-4030-8d36-1705a6f1ac83" />

## Output
<img width="1270" height="200" alt="Screenshot 2026-12-18 134648" src="https://github.com/user-attachments/assets/6d2e4d14-6de1-4026-a91e-3fcbbb23f2aa" />

## Result
