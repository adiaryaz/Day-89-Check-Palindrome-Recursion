# Day-89-Check-Palindrome-Recursion

Day 89/100 - Python Program to Check whether a String is Palindrome or not using Recursion

# Check if a String is a Palindrome (Recursive)

A program to dynamically evaluate whether a user-provided string reads the same forwards and backwards by implementing a recursive algorithm that progressively compares the outermost characters.

## 📝 Description

This program analyzes a string of text inputted by the user to determine if it is a palindrome using recursion instead of iterative loops or standard string reversal slicing.

The core logic is handled within the `is_palindrome_recursive(s)` function. To ensure accurate evaluation, the driver code first sanitizes the raw input string by removing spaces (`string.replace(" ", "")`) and converting it entirely to lowercase (`.lower()`). This processed string is then passed into the recursive function.

The function operates on two crucial base cases:

1. **Length Check:** `if len(s) <= 1:` evaluates to `True`. If the string is reduced to a single character or becomes empty, all preceding character pairs have matched, meaning the string is a valid palindrome.


2. **Mismatch Check:** `if s[0] != s[-1]:` evaluates to `False`. If the first character does not match the last character, the recursion instantly breaks because the sequence is definitively not a palindrome.



If neither base case is triggered, the recursive step executes: `return is_palindrome_recursive(s[1:-1])`. This calls the function again, passing a newly sliced string that strips away the outer characters that were just successfully compared, continuing the process inwards until a base case is met.

---

## 🎯 Problem Statement

### Input:

* **Input 1:** A string of text provided by the user via the terminal prompt.



### Output:

* If True: A formatted string stating: "[string] is a palindrome.".


* If False: A formatted string stating: "[string] is not a palindrome.".



### Rules:

1. The program must prompt the user to input a string.


2. The input string must be sanitized by removing spaces and converting to lowercase prior to evaluation.


3. The core logic must be encapsulated in a recursive function named `is_palindrome_recursive(s)`.


4. The function must establish base cases returning `True` for length $\le 1$ and `False` for character mismatches.


5. The recursive step must slice the string inward using `s[1:-1]`.


6. The driver code must capture the boolean return value and print the original string with the appropriate statement.



---

## 💡 Examples

### Example 1 (Standard Word)

**Input:**

```text
radar

```

**Output:**

```text
radar is a palindrome.

```

**Explanation:** The recursion checks 'r' == 'r', then slices to "ada". It checks 'a' == 'a', then slices to "d". The length of "d" is 1, triggering the base case to return `True`.

### Example 2 (Phrases with Spaces and Mixed Cases)

**Input:**

```text
Step on no pets

```

**Output:**

```text
Step on no pets is a palindrome.

```

**Explanation:** The driver code first preprocesses the phrase into "steponnopets". The recursive function then safely slices through the sanitized string from the outside in, validating the palindrome without space or case interference.

### Example 3 (Not a Palindrome)

**Input:**

```text
Python

```

**Output:**

```text
Python is not a palindrome.

```

**Explanation:** The preprocessed string is "python". On the very first recursive check, 'p' does not equal 'n'. The condition `s[0] != s[-1]` is met, and the function immediately returns `False`.

---

## 🚀 How to Use

1. **Clone this repository** (or save the script as "Day 89.py").

```bash
git clone https://github.com/adiaryaz/Day-89-Check-Palindrome-Recursion.git
cd check-palindrome-recursion

```

2. **Run the program**:

```bash
python "Day 89.py"

```

Enter any word, phrase, or sentence when prompted to watch the recursive function slice its way inward to determine if it is a perfect palindrome!
