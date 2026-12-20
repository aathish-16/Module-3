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

<img width="638" height="326" alt="m3 2" src="https://github.com/user-attachments/assets/c584566a-be4a-440f-815a-88f97d9b0bdf" />


## Output
<img width="407" height="170" alt="m3 2o" src="https://github.com/user-attachments/assets/9155a8d8-a0b6-453b-971b-f1a30a7ffd1c" />

## Result
Successfully wrote a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.
