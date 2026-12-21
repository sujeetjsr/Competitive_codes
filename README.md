<div align="center">

# Python Lab Programs

### College Python Labs

**53 programs** in one Jupyter notebook, with each question, the code and sample outputs.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](./Sujeet_Sahni.ipynb)
[![Programs](https://img.shields.io/badge/Programs-53-2ea44f?style=for-the-badge)](#table-of-contents)

</div>

## About

This repository collects Python lab programs in [`Sujeet_Sahni.ipynb`](./Sujeet_Sahni.ipynb). They cover number problems, lists, strings, matrices, recursion, searching, small games, patterns and basic data structures.

## Repository Structure

```text
python-lab-programs/
├── Sujeet_Sahni.ipynb   # All programs and outputs
└── README.md            # Questions, code and sample outputs
```

## Getting Started

You need Python 3.10 or newer and Jupyter. NumPy and pandas are used by one program.

```bash
pip install notebook numpy pandas
jupyter notebook Sujeet_Sahni.ipynb
```

Run the cells one at a time, because many wait for keyboard input.

## Table of Contents

- [1. Number Checks](#1-number-checks)
  - [1.1 Split even and odd numbers](#11-split-even-and-odd-numbers)
  - [1.2 Filter prime numbers](#12-filter-prime-numbers)
  - [1.3 Perfect number](#13-perfect-number)
  - [1.4 Harshad number](#14-harshad-number)
- [2. Lists and Sets](#2-lists-and-sets)
  - [2.1 Frequency of elements](#21-frequency-of-elements)
  - [2.2 Read a list from input](#22-read-a-list-from-input)
  - [2.3 Alternating sum](#23-alternating-sum)
  - [2.4 Second maximum](#24-second-maximum)
  - [2.5 Collatz sequence](#25-collatz-sequence)
  - [2.6 List operations](#26-list-operations)
  - [2.7 Set operations](#27-set-operations)
- [3. Conditionals](#3-conditionals)
  - [3.1 French articles for country names](#31-french-articles-for-country-names)
- [4. Validation](#4-validation)
  - [4.1 Identifier check with manual rules](#41-identifier-check-with-manual-rules)
  - [4.2 Identifier check: isidentifier()](#42-identifier-check-isidentifier)
  - [4.3 Password rules and login](#43-password-rules-and-login)
  - [4.4 Password rules with typing effect](#44-password-rules-with-typing-effect)
- [5. Matrices and Number Puzzles](#5-matrices-and-number-puzzles)
  - [5.1 Row and column sums](#51-row-and-column-sums)
  - [5.2 Power of two](#52-power-of-two)
  - [5.3 Happy number](#53-happy-number)
- [6. Words and Factors](#6-words-and-factors)
  - [6.1 Words starting with a vowel](#61-words-starting-with-a-vowel)
  - [6.2 Odd factors](#62-odd-factors)
- [7. map, join and split](#7-map-join-and-split)
  - [7.1 Squares with map](#71-squares-with-map)
  - [7.2 Word lengths](#72-word-lengths)
  - [7.3 Join squares](#73-join-squares)
  - [7.4 Numbers to strings](#74-numbers-to-strings)
  - [7.5 Join names](#75-join-names)
  - [7.6 Flatten a matrix to text](#76-flatten-a-matrix-to-text)
  - [7.7 Text to matrix](#77-text-to-matrix)
  - [7.8 Matrix transformation](#78-matrix-transformation)
- [8. Bits and Recursion](#8-bits-and-recursion)
  - [8.1 Chained XOR](#81-chained-xor)
  - [8.2 Count digits](#82-count-digits)
  - [8.3 Armstrong number](#83-armstrong-number)
- [9. Searching and Statistics](#9-searching-and-statistics)
  - [9.1 Second largest element](#91-second-largest-element)
  - [9.2 Most repeated element](#92-most-repeated-element)
  - [9.3 Mean](#93-mean)
  - [9.4 NumPy and pandas](#94-numpy-and-pandas)
- [10. Games and Apps](#10-games-and-apps)
  - [10.1 Number guessing game](#101-number-guessing-game)
  - [10.2 Shopping cart](#102-shopping-cart)
  - [10.3 Rock, Paper, Scissors](#103-rock-paper-scissors)
  - [10.4 Password generator](#104-password-generator)
  - [10.5 Password guessing demo](#105-password-guessing-demo)
  - [10.6 Password strength report](#106-password-strength-report)
- [11. Array Practice](#11-array-practice)
  - [11.1 Two largest values](#111-two-largest-values)
  - [11.2 Odd or even with bits](#112-odd-or-even-with-bits)
  - [11.3 k-th element from the top](#113-k-th-element-from-the-top)
- [12. Patterns](#12-patterns)
  - [12.1 Inverted triangle](#121-inverted-triangle)
  - [12.2 Right-aligned triangle](#122-right-aligned-triangle)
  - [12.3 Centred pyramid](#123-centred-pyramid)
  - [12.4 Number pyramid](#124-number-pyramid)
  - [12.5 Number triangle](#125-number-triangle)
- [13. Data Structures](#13-data-structures)
  - [13.1 Stack](#131-stack)
  - [13.2 Circular queue](#132-circular-queue)
  - [13.3 Linked list](#133-linked-list)

## Programs at a Glance

| # | Topic | Programs |
|---|---|:---:|
| 1 | Number Checks | 4 |
| 2 | Lists and Sets | 7 |
| 3 | Conditionals | 1 |
| 4 | Validation | 4 |
| 5 | Matrices and Number Puzzles | 3 |
| 6 | Words and Factors | 2 |
| 7 | map, join and split | 8 |
| 8 | Bits and Recursion | 3 |
| 9 | Searching and Statistics | 4 |
| 10 | Games and Apps | 6 |
| 11 | Array Practice | 3 |
| 12 | Patterns | 5 |
| 13 | Data Structures | 3 |
| | **Total** | **53** |

## 1. Number Checks

### 1.1 Split even and odd numbers

> **Question:** Split a list into even and odd numbers.

```python
a=[2,5,7,12,18,19,20]
b=[i for i in a if i%2==0]
c=[i for i in a if i%2!=0]
print(b)
print(c)
```

**Output:**

```text
[2, 12, 18, 20]
[5, 7, 19]
```

---

### 1.2 Filter prime numbers

> **Question:** Print only the prime numbers in a list.

```python
def is_prime(x):
    for i in range(2,int(x**0.5)+1):
        if x%i==0:
            return False
    return True
a = [5, 7, 9, 11, 12, 16, 19]
b = [x for x in a if is_prime(x)]
print(b)
```

**Output:**

```text
[5, 7, 11, 19]
```

---

### 1.3 Perfect number

> **Question:** Check whether a number equals the sum of its proper divisors.

```python
n=int(input("Enter a number:"))
check=sum([i for i in range(1,n+1) if n%i==0 and i!=n])
print("Given number is a perfect number" if check==n else "Given is not a perfect number")
```

**Output:**

```text
Enter a number: 6
Given number is a perfect number
```

---

### 1.4 Harshad number

> **Question:** Check whether a number is divisible by the sum of its digits.

```python
n=int(input("Enter a number:"))
print("Given number is a harshad number" if n%sum([int(i) for i in str(n)])==0 else "Given is not a harshad number")
```

**Output:**

```text
Enter a number: 18
Given number is a harshad number
```

---

## 2. Lists and Sets

### 2.1 Frequency of elements

> **Question:** Count how often each element appears in a list.

```python
a=[1,1,3,3,3,4,4,1,5,7,5]
d={x:a.count(int(x)) for x in set(a)}
for i in d:
    print(f"Frequency of {i} is {d[i]}")
```

**Output:**

```text
Frequency of 1 is 3
Frequency of 3 is 3
Frequency of 4 is 2
Frequency of 5 is 2
Frequency of 7 is 1
```

---

### 2.2 Read a list from input

> **Question:** Read a list of integers using a comprehension and using map().

```python
#method 1
l=[int(i) for i in input("Enter a list space seperated:").split()]
print(l)
#method 2
l=list(map(int,input("Enter a list space seperated:").split()))
print(l)
```

**Output:**

```text
Enter a list space seperated: 10 20 30
[10, 20, 30]
Enter a list space seperated: 10 20 30
[10, 20, 30]
```

---

### 2.3 Alternating sum

> **Question:** Add the elements at even positions and subtract those at odd positions.

```python
l=[int(i) for i in input("Enter a list space seperated:").split()]
print(sum([l[i] if i%2==0 else -l[i] for i in range(len(l))]))
```

**Output:**

```text
Enter a list space seperated: 10 20 30 40
-20
```

---

### 2.4 Second maximum

> **Question:** Find the second maximum of a list.

```python
#WAP to find a second maximum of a list
l = [int(i) for i in input("Enter a list space separated:").split()]
print(f"Second Maximum is : {max([i for i in l if i != max(l)]) }")
```

**Output:**

```text
Enter a list space separated: 10 20 30 40 50
Second Maximum is : 40
```

---

### 2.5 Collatz sequence

> **Question:** Print the Collatz sequence from a number down to 1.

```python
n = int(input("enter a number: "))
c = []
while n != 1:
    if n % 2 == 0:
        n = n // 2
    else:
        n = 3 * n + 1
    c.append(n)
print(c)
```

**Output:**

```text
enter a number:  5
[16, 8, 4, 2, 1]
```

---

### 2.6 List operations

> **Question:** Show even-index elements, even values, the reverse, first and last of an input list and a random list.

```python
import random as r
def response(l:list):
    return f"""\nAll Elements of Even Index: {[val for i,val in enumerate(l) if i%2==0]}\nAll Elements that are even: {[i for i in l if i%2==0]}\nAll Elements in reverse order: {l[::-1]}\nThe first element: {l[0]}\nThe last element {l[-1]}"""
l=[int(i) for i in input("Enter 10 numbers between 1-100").split()]
lr=[r.randrange(1,101) for i in range(10)]

print(response(l))
print(response(lr))
```

**Output:**

```text
Enter 10 numbers between 1-100 10 20 30

All Elements of Even Index: [10, 30]
All Elements that are even: [10, 20, 30]
All Elements in reverse order: [30, 20, 10]
The first element: 10
The last element 30

All Elements of Even Index: [19, 28, 11, 81, 31]
All Elements that are even: [28, 6, 64]
All Elements in reverse order: [85, 31, 87, 81, 64, 11, 6, 28, 31, 19]
The first element: 19
The last element 85
```

---

### 2.7 Set operations

> **Question:** Show the union and common elements of two sets.

```python
s1=set(int(i) for i in input("Enter elements for set1 (space seperated): ").split())
s2=set(int(i) for i in input("Enter elements for set2 (space seperated): ").split())
print(f"1) Both set elements {s1|s2}")
print(f"2) Common Elements: {s1&s2}")
print(f"3) Set 1: {s1}\n4) Set 2: {s2}")
```

**Output:**

```text
Enter elements for set1 (space seperated):  1 2 3 4 5 5 
Enter elements for set2 (space seperated):  1 2 3 45 6
1) Both set elements {1, 2, 3, 4, 5, 6, 45}
2) Common Elements: {1, 2, 3}
3) Set 1: {1, 2, 3, 4, 5}
4) Set 2: {1, 2, 3, 6, 45}
```

---

## 3. Conditionals

### 3.1 French articles for country names

> **Question:** Choose a French article for a country name.

**Note:** the second `elif` is always true, so most names get `les`.

```python
country_name=input("Enter a country name")
if country_name.lower() in ['belize','cambodge','mexique','mozambique','zaire','zimbabwe']:
    print(f"le {country_name}")
elif (country_name.lower() in 'etasts-unis','pays-bas'):
    print(f"les {country_name}")
elif ((country_name.lower()).startswith(x) for x in 'aeiou'):
    print(f"I {country_name}")
elif country_name.endswith('e'):
    print(f"la {country_name}")
else:
    print(f"la {country_name}")
```

---

## 4. Validation

### 4.1 Identifier check with manual rules

> **Question:** Check an identifier using the keyword module and character checks.

**Approach 1**

```python
#WAP to check a given identifier is valud or invalid

import keyword as k
identifier=input("Enter a String to check for Valid Identifier:")

if not k.iskeyword(identifier) and (identifier[0].isalpha() or identifier[0]=='_') and (False if False in [False if not i.isalnum() and i!='_' else True for i in identifier] else True):
    print("Entered Identifier is a Valid Python Identifier")
else:
    print("Entered Identifier is not a Valid Python IPASSWPRDdentifier")
```

**Output:**

```text
Enter a String to check for Valid Identifier: sujeet_sahni
Entered Identifier is a Valid Python Identifier
```

**Approach 2**

```python
#WAP to check a given identifier is valud or invalid
import keyword as k
identifier=input("Enter a String to check for Valid Identifier:")
print("Entered Identifier is a Valid Python Identifier" if not k.iskeyword(identifier) and (identifier[0].isalpha() or identifier[0]=='_') and (False if False in [False if not i.isalnum() and i!='_' else True for i in identifier] else True) else "Entered Identifier is not a Valid Python Identifier")
```

**Output:**

```text
Enter a String to check for Valid Identifier: sujeet@sahni
Entered Identifier is not a Valid Python Identifier
```

---

### 4.2 Identifier check: isidentifier()

> **Question:** Check an identifier using str.isidentifier().

```python
identifier=input("Enter a String to check for Valid Identifier:")
print("Entered Identifier is a Valid Python Identifier" if identifier.isidentifier() else "Entered Identifier is not a Valid Python Identifier")
```

**Output:**

```text
Enter a String to check for Valid Identifier: dzv
Entered Identifier is a Valid Python Identifier
```

---

### 4.3 Password rules and login

> **Question:** Ask for a password until it meets every rule, then verify a login.

```python
while(True):
    password=input("Enter a password:")
    if len(password)<8:
        print("Invalid Password! Password must be of atleast 8 Characters\n")
        continue
    if not any(char.isupper() for char in password):
        print("Invalid Password! Password must have one Upper-Case Character\n")
        continue
    if not any(char.islower() for char in password):
        print("Invalid Password! Password must have one Lower-Case Character\n")
        continue
    if not any(not i.isalnum() for i in password):
        print("Invalid Password! Password must have one Special Character (@#$%&!)\n")
        continue
    if not any(i.isdigit() for i in password):
        print("Invalid Password! Password must have one Numeric Character (0-9)\n")
        continue
    if password[0].isdigit():
        print("Invalid Password! Password must start with alphabet\n")
        continue
    break

print("Password Saved!!!")
check=input("Enter Password (Log-in)")
print("Login Successful "if check==password else "Password Mismatched.")
```

**Output:**

```text
Enter a password: sujeet#1234S
Password Saved!!!
Enter Password (Log-in) sujeet#1234S
Login Successful
```

---

### 4.4 Password rules with typing effect

> **Question:** Do the same password check, printing messages one character at a time.

```python
import time as t
def writer(string):
    for i in string:
        print(i,end="")
        t.sleep(0.1)
while(True):
    password=input("Enter a password:")
    if len(password)<8:
        writer("Invalid Password! Password must be of atleast 8 Characters\n")
        continue
    if not any(char.isupper() for char in password):
        writer("Invalid Password! Password must have one Upper-Case Character\n")
        continue
    if not any(char.islower() for char in password):
        writer("Invalid Password! Password must have one Lower-Case Character\n")
        continue
    if not any(not i.isalnum() for i in password):
        writer("Invalid Password! Password must have one Special Character (@#$%&!)\n")
        continue
    if not any(i.isdigit() for i in password):
        writer("Invalid Password! Password must have one Numeric Character (0-9)\n")
        continue
    if password[0].isdigit():
        writer("Invalid Password! Password must start with alphabet\n")
        continue
    break

writer("Password Saved!!!")
check=input("Enter Password (Log-in)")
writer("Login Successful "if check==password else "Password Mismatched.")
```

**Output:**

```text
Enter a password: sujeet
Invalid Password! Password must be of atleast 8 Characters
Enter a password: Sujeet123456
Invalid Password! Password must have one Special Character (@#$%&!)
```

---

## 5. Matrices and Number Puzzles

### 5.1 Row and column sums

> **Question:** Read a 3x3 matrix and print its row and column sums.

**Approach 1**

```python
a=[[int(i) for i in input(f"Enter 3 element for row {j+1}: ").split()]  for j in range(3)]
for i in a: print(*i)
print(f"row wise sum: {[sum(k) for k in a  if sum(k)>0 ]}")
cols=[]
for k in range(3):
    col=[]
    for i in range(3):
        if(a[i]!=[]):
            col.append(a[i][k])
    cols.append(col)
sum_cols=[sum(i) for i in cols if sum(i)>0]  
print(f"Column wise sum: {sum_cols}")
```

**Output:**

```text
Enter 3 element for row 1:  1 2 3
Enter 3 element for row 2:  
Enter 3 element for row 3:  4 5 6
1 2 3

4 5 6
row wise sum: [6, 15]
Column wise sum: [5, 7, 9]
```

**Approach 2**

```python
a=[[int(i) for i in input(f"Enter 3 element for row {j+1}: ").split()]  for j in range(3)]
for i in a: print(*i)
print(f"Row wise sum: {[sum(k) for k in a  if sum(k)>0 ]}")
print(f"Column wise sum: {[sum(i) for i in [[i[k]for i in a if(i!=[])] for k in range(3)] if sum(i)>0]}")
```

**Output:**

```text
Enter 3 element for row 1:  1 2 3
Enter 3 element for row 2:  4 5 6
Enter 3 element for row 3:  7 8 9
1 2 3
4 5 6
7 8 9
Row wise sum: [6, 15, 24]
Column wise sum: [12, 15, 18]
```

---

### 5.2 Power of two

> **Question:** Check whether a number is a power of two using bit operations.

```python
a=int(input("Enter a number:"))
if(a&(a-1)==0):
    print("yes")
else:
    print('NO')
```

**Output:**

```text
Enter a number: 512
yes
```

---

### 5.3 Happy number

> **Question:** Check whether a number is a happy number.

```python
def happy_number(num):
    l=[]
    n=num
    val=0
    while(True):
        val=sum([int(i)**2 for i in str(n)])
        n=val
        if (val not in l):
            l.append(val)
        else:
            return (False,l)
        if l[-1]==1:
         return (True,l)
    

n=int(input("Enter a number"))
is_happy=happy_number(n)
print(is_happy[1])
print("Given is a Happy Number"  if is_happy[0] else "Given is not a happy number")
```

**Output:**

```text
Enter a number 19
[82, 68, 100, 1]
Given is a Happy Number
```

---

## 6. Words and Factors

### 6.1 Words starting with a vowel

> **Question:** Display the words that start with a vowel.

**Approach 1**

```python
#WAP to display all words of a list starts with a vowel

def vowel_list(l:list[str])->list[str]:
    return [i for i in l if i[0].lower() in "aeiou"]
l=[i for i in input("Enter a list of words (Space Seperated)").split()]
print(vowel_list(l))
```

**Output:**

```text
Enter a list of words (Space Seperated) apple orange custard
['apple', 'orange']
```

**Approach 2**

```python
l=[i for i in input("Enter a list of words (Space Seperated)").split()]
print([i for i in l if i[0].lower() in "aeiou"])
```

**Output:**

```text
Enter a list of words (Space Seperated) apple orange custard
['apple', 'orange']
```

---

### 6.2 Odd factors

> **Question:** Display the odd factors of a number, excluding 1 and itself.

```python
#WAP to display all odd factors of a given number
def odd_factor(l:int)->list[int]:
    return [i for i in range(2,l) if l%i==0 and i%2!=0]
    
l=int(input("Enter a Number:"))
print(*odd_factor(l),sep=", ")
```

**Output:**

```text
Enter a Number: 69
3, 23
```

---

## 7. map, join and split

### 7.1 Squares with map

> **Question:** Square each element using map().

```python
def square(x):
    return x**2
s=[1,2,3,4,5]
print(list(map(square,s)))
```

**Output:**

```text
[1, 4, 9, 16, 25]
```

---

### 7.2 Word lengths

> **Question:** Find the length of each name using map().

```python
a=['amit','sumit','sujeet']
print(list(map(len,a)))
```

**Output:**

```text
[4, 5, 6]
```

---

### 7.3 Join squares

> **Question:** Print squares separated by commas using map(), lambda and join().

```python
s=[1,2,3,4,5]
print(" , ".join(list(map(lambda x: str(x*x),s))))
```

**Output:**

```text
1 , 4 , 9 , 16 , 25
```

---

### 7.4 Numbers to strings

> **Question:** Convert integers to strings using map().

```python
a=[1,2,3,4,5]
print(list(map(str,a)))
```

**Output:**

```text
['1', '2', '3', '4', '5']
```

---

### 7.5 Join names

> **Question:** Join a list of names into one string.

```python
a=['amit','sumit','sujeet']
print(", ".join(a))
```

**Output:**

```text
amit, sumit, sujeet.
```

---

### 7.6 Flatten a matrix to text

> **Question:** Join a matrix into text with different separators.

```python
a=[[1,2,3],[4,5,6],[7,8,9]]
print("".join([str(j) for i in a for j in i]))
print(",".join([str(j) for i in a for j in i]))
print(";".join([",".join(map(str, i)) for i in a]))
```

**Output:**

```text
123456789
1,2,3,4,5,6,7,8,9
1,2,3;4,5,6;7,8,9
```

---

### 7.7 Text to matrix

> **Question:** Turn a delimited string into a list of lists.

**Approach 1**

```python
a='1,2,3;4,5,6;7,8,9'
b=a.split(';')
c=[]
for i in b:
    d=[int(j) for j in i.split(',')]
    c.append(d)
print(c)
```

**Output:**

```text
[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
```

**Approach 2**

```python
a='1,2,3;4,5,6;7,8,9'
print([[int(j) for j in i.split(',')]for i in a.split(';')])
```

**Approach 3**

```python
a='1,2,3;4,5,6;7,8,9'
print([list(map(int,i.split(','))) for i in a.split(';')])
```

**Output:**

```text
[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
```

---

### 7.8 Matrix transformation

> **Question:** Build a new binary matrix by comparing row sums with column sums.

```python
s='1,0,1;0,0,1;1,1,0'
b=[list(map(int,i.split(','))) for i in s.split(';')]
row_sum=[sum(i) for i in b]
col_sum=[sum(i) for i in [[i[k]for i in b if(i!=[])] for k in range(3)] if sum(i)>0]
check=[[1 if i==j else 0 for j in col_sum] for i in row_sum] 
result=";".join([",".join(map(str, i)) for i in check])
print(f"""Initial Array: {s}\nStep-1: {b}\nStep-2: {row_sum}\nStep-3: {col_sum}\nStep-4: {check}\nResult: {result}""")
```

**Output:**

```text
Initial Array: 1,0,1;0,0,1;1,1,0
Step-1: [[1, 0, 1], [0, 0, 1], [1, 1, 0]]
Step-2: [2, 1, 2]
Step-3: [2, 1, 2]
Step-4: [[1, 0, 1], [0, 1, 0], [1, 0, 1]]
Result: 1,0,1;0,1,0;1,0,1
```

---

## 8. Bits and Recursion

### 8.1 Chained XOR

> **Question:** Evaluate a chain of XOR operations.

```python
binary=str(2^3^4^3^2^5)
print(binary)
```

**Output:**

```text
1
```

---

### 8.2 Count digits

> **Question:** Count the digits of a number using recursion.

```python
def count_recursive(num):
    return 0 if num == 0 else 1+count_recursive(num//10)
print(count_recursive(1234))
```

**Output:**

```text
4
```

---

### 8.3 Armstrong number

> **Question:** Check whether a number is an Armstrong number.

**Approach 1**

```python
def isarmstrong(val):
    return True if sum(int(i)**len(str(val)) for i in str(val)) == val else False
val=int(input("Enter a Number:"))
print(f"Given {val} is an armstrong number" if isarmstrong(val) else f"Given is Not a armstrong Number")
```

**Output:**

```text
Enter a Number: 153
Given 153 is an armstrong number
```

**Approach 2**

```python
def isarmstrong_recursive(val,original):
    if val==0:
        return 0
    else:
        return (val%10)**len(str(original))+isarmstrong_recursive(val//10,original)
val=int(input("Enter a Number:"))
global val
print(f"Given {val} is an armstrong number" if isarmstrong_recursive(val,val) == val else f"Given is Not a armstrong Number")
```

**Output:**

```text
Enter a Number: 153
153
Given 153 is an armstrong number
```

**Approach 3**

```python
def count_recursive(num):
    return 0 if num == 0 else 1+count_recursive(num//10)

def armstrong_recursive(val,power):
    if val==0:
        return 0
    else:
        return (val%10)**power+armstrong_recursive(val//10,power)
def isarmstrong1(val):
    power=count_recursive(val)
    return True if armstrong_recursive(val,power) == val else False
val=int(input("Enter a Number:"))
print(f"Given {val} is an armstrong number" if isarmstrong1(val) else f"Given is Not a armstrong Number")
```

**Output:**

```text
Enter a Number: 153
Given 153 is an armstrong number
```

---

## 9. Searching and Statistics

### 9.1 Second largest element

> **Question:** Find the second largest element of an array.

**Note:** approach 3 misses a second largest value that appears after the largest.

**Approach 1**

```python
def second_largest(array):
    return max([i for i in array if i!= max(array)])
a=[2,7,5,8,19,15,25]
print("Second Largest element of the given array is: ", second_largest(a))
```

**Output:**

```text
Second Largest element of the given array is:  19
```

**Approach 2**

```python
def largest(array):
    largest=array[0]
    for i in array:
        if i>largest: 
            largest=i
    return largest
    
def second_largest(array):
    largest_val=largest(array)
    second=array[0]
    for i in array:
        if i>second and i<largest_val:
            second=i
    return second
a=[2,7,5,8,19,15,25]
print("Second Largest element of the given array is: ", second_largest(a))
```

**Output:**

```text
Second Largest element of the given array is:  19
```

**Approach 3**

```python
def second_largest_direct(array):
    largest=array[0]
    second_largest=array[0]
    for i in array:
        if i>largest:
            second_largest=largest
            largest=i
    return second_largest
    
a=[2,7,5,8,19,15,25]
print("Second Largest element of the given array is: ", second_largest_direct(a))
```

**Output:**

```text
Second Largest element of the given array is:  19
```

---

### 9.2 Most repeated element

> **Question:** Find the most repeated element.

```python
def max_repeated(a):
    dict={i:a.count(i) for i in set(a)}
    return [i for i,val in dict.items() if val==max(dict.values())]
a=[1,1,2,2,3,3,3,3,4,4,4,5]
print('The Most Repeated number from the given array is ',max_repeated(a))
```

**Output:**

```text
The Most Repeated number from the given array is  [3]
```

---

### 9.3 Mean

> **Question:** Find the mean using the statistics module.

```python
import statistics as s
a=[1,1,2,2,3,3,3,3,4,4,4,5]
print(s.mean(a))
```

**Output:**

```text
2.9166666666666665
```

---

### 9.4 NumPy and pandas

> **Question:** Display a NumPy array as a pandas DataFrame.

```python
import numpy as np
import pandas as pd

n=np.array([[1,2,3,4,5],[1,2,3,4,5]])
print(pd.DataFrame(n))
```

**Output:**

```text
   0  1  2  3  4
0  1  2  3  4  5
1  1  2  3  4  5
```

---

## 10. Games and Apps

### 10.1 Number guessing game

> **Question:** Guess a random number from 1 to 100 in five attempts.

```python
import random as r
val = r.randint(1,100)
for i in range(5):
    ans=int(input("Enter a number:"))
    if ans==val:
        print("Congratulations you win")
        break
    elif ans<val:
        print("Too Low")
    elif ans>val:
        print("Too High")
else:
    print("You Loose")
    print("The correct answer is:",val)
```

**Output:**

```text
Enter a number: 50
Too High
Enter a number: 10
Too Low
Enter a number: 25
Too Low
Enter a number: 35
Too Low
Enter a number: 45
Too High
You Loose
The correct answer is: 43
```

---

### 10.2 Shopping cart

> **Question:** Build a shopping cart with discounts of 10% (50K+), 20% (100K+) and 30% (200K+).

**Note:** anything above ₹10,000 up to ₹2,00,000 gets 20%, so the 10% slab never applies.

```python
items = {
    1: {"Laptop": 50000},
    2: {"Mobile": 25000},
    3: {"Basmati Rice (1kg)": 110},
    4: {"Wheat Flour (5kg)": 245},
    5: {"Toor Dal (1kg)": 160},
    6: {"Sunflower Oil (1L)": 135},
    7: {"Amul Butter (500g)": 280},
    8: {"Milk (1L)": 66},
    9: {"Sugar (1kg)": 45},
    10: {"Tea Powder (250g)": 150},
    11: {"Coffee Powder (100g)": 210},
    12: {"Salt (1kg)": 28},
    13: {"Maggi Noodles (Pack of 4)": 60},
    14: {"Eggs (1 Dozen)": 84},
    15: {"Paneer (200g)": 90},
    16: {"Onions (1kg)": 40},
    17: {"Potatoes (1kg)": 35}
}

cart_item=[]
cart_val=0

continue_buy='y'
while(continue_buy.lower()=='y'):
    print("Available Items:")
    for key, sub_dict in items.items():
        name = list(sub_dict.keys())[0]
        price = list(sub_dict.values())[0]
        print(f"{key}. {name} - ₹{price}")
   
    choice=int(input("Enter the item you want to purchase:"))
    if choice<1 or choice>17:
        print("Enter a valid choice")
        continue
    print(f"""You Selected: 
                {list(items[choice].keys())[0]} - ₹{list(items[choice].values())[0]} """)
    quantity=int(input("Enter The quantity: "))
    cart_item.append([list(items[choice].keys())[0],quantity,choice])
    cart_val+=list(items[choice].values())[0]*quantity
    continue_buy=input("Do you want to continue shopping: (y/n)")
print("="*50)
print("Checkout:")
print("Items In the Cart:")
print("Item           Quantity           Price         Total")
for i in cart_item:
    price=list(items[i[2]].values())[0]
    print(f"{i[0]}         {i[1]}               {price}                  {price*i[1]}")
print("-"*35)
print("Total: ",cart_val)
print("-"*75)
if cart_val>200000:
    print("Congratulations You are elidible for 30% discount")
    final=cart_val-((cart_val//10)*3)
    print("Total Payable Amount After Discount: ",final)
    print("-"*35)
    print("You Saved",(cart_val//10)*3)
    print("-"*35)
    
elif cart_val>10000:
    print("Congratulations You are elidible for 20% discount")
    final=cart_val-((cart_val//10)*2)
    print("Total Payable Amount After Discount: ",final)
    print("-"*35)
    print("You Saved",(cart_val//10)*2)
    print("-"*35)
elif cart_val>=50000:
    print("Congratulations You are elidible for 10% discount")
    final=cart_val-(cart_val//10)
    print("Total Payable Amount After Discount: ",final)
    print("-"*35)
    print("You Saved",(cart_val//10)*1)
    print("-"*35)
else:
    print("Total Payable amount is: ",cart_val)
print("Thanks For Shopping")
```

**Output:**

```text
Available Items:
1. Laptop - ₹50000
2. Mobile - ₹25000
3. Basmati Rice (1kg) - ₹110
4. Wheat Flour (5kg) - ₹245
5. Toor Dal (1kg) - ₹160
6. Sunflower Oil (1L) - ₹135
7. Amul Butter (500g) - ₹280
8. Milk (1L) - ₹66
9. Sugar (1kg) - ₹45
10. Tea Powder (250g) - ₹150
11. Coffee Powder (100g) - ₹210
12. Salt (1kg) - ₹28
13. Maggi Noodles (Pack of 4) - ₹60
14. Eggs (1 Dozen) - ₹84
15. Paneer (200g) - ₹90
16. Onions (1kg) - ₹40
17. Potatoes (1kg) - ₹35
Enter the item you want to purchase: 1
You Selected: 
                Laptop - ₹50000 
Enter The quantity:  25
Do you want to continue shopping: (y/n) n
==================================================
Checkout:
Items In the Cart:
Item           Quantity           Price         Total
Laptop         25               50000                  1250000
-----------------------------------
Total:  1250000
---------------------------------------------------------------------------
Congratulations You are elidible for 30% discount
Total Payable Amount After Discount:  875000
-----------------------------------
You Saved 375000
-----------------------------------
Thanks For Shopping
```

---

### 10.3 Rock, Paper, Scissors

> **Question:** Play Rock, Paper, Scissors until someone reaches 3 points.

```python
import random as r
human_score=0
system_score=0
while (human_score<3 and system_score<3):
    system_choice=r.randint(1,3)
    choice_dic={1:"Rock", 2: "Paper", 3:"Scessors"}
    print("Select an Option")
    print("""
    1 for Rock
    2 for Paper
    3 for Scissor""")
    human_choice=int(input("Enter you move:"))
    if(human_choice==system_choice):
        print("Both played the same :)")
    elif ((human_choice==1 and system_choice==2) or (human_choice==2 and system_choice==3) or (human_choice==3 and system_choice==1)):
        print("You Loose a point, System Choice is", choice_dic[system_choice])
        system_score+=1
        print(f"""Scores: 
                You: {human_score}
                System: {system_score}""")
    else:
        print("You Win a point, System Choice is", choice_dic[system_choice])
        human_score+=1
        print(f"""Scores: 
                You: {human_score}
                System: {system_score}""")
print("="*50)
print("----------------- Game Over ------------------")
print("Winner is human" if(human_score==3) else "Winner is system")
```

**Output:**

```text
Select an Option

    1 for Rock
    2 for Paper
    3 for Scissor
Enter you move: 1
You Win a point, System Choice is Scessors
Scores: 
                You: 1
                System: 0
Select an Option

    1 for Rock
    2 for Paper
    3 for Scissor
Enter you move: 3
You Win a point, System Choice is Paper
Scores: 
                You: 2
                System: 0
Select an Option

    1 for Rock
    2 for Paper
    3 for Scissor
Enter you move: 2
You Win a point, System Choice is Rock
Scores: 
                You: 3
                System: 0
==================================================
----------------- Game Over ------------------
Winner is human
```

---

### 10.4 Password generator

> **Question:** Generate a random password of a given length.

```python
import random as r
def gen_password(size:int)->str:
    password_str=''
    for i in range(size):
        password_str+=chr(r.randint(33,126))
    return password_str

n:int = int(input("Enter the size of the password:"))
print(gen_password(n))
```

**Output:**

```text
Enter the size of the password: 56
$=Q`WseU'.`Kw#l"a5LaDU"F|qkK"QtY3Qec%U=!uL?NA\w}|JJj:5zH
```

---

### 10.5 Password guessing demo

> **Question:** Guess a password by trying random strings.

**Note:** run the password generator first. This search will practically never finish, so interrupt the kernel.

```python
def pass_cracker(x:str):
    passw=gen_password(len(x))
    i=1
    while passw!=x:
        print(f"{i} -> {passw}")
        i+=1
        passw=gen_password(len(x))
    print(f"password guessed at {i} time and your password is {passw}")
pass_cracker("Sujeet#1919")
```

---

### 10.6 Password strength report

> **Question:** Report which password rules pass and which fail.

```python
def  check_pass(password:str, confirm_password:str)->bool:
  password_match=False
  one_digit=False
  one_upper=False
  one_lower=False
  one_special=False
  len_check=False

  passed_cases = []
  failed_cases = []

  print("\n")
  print("-"*50)

  if(len(password)>=8):
    len_check=True
    passed_cases.append(f"Password Length Test [Pass]: Passwords is {len(password)} long")
  else:
    failed_cases.append(f"Password Length Test [Fail]: Passwords must be 8 Digit Long, but given Password is {len(password)} long")

  if(password==confirm_password):
    password_match=True
    passed_cases.append("Password Match Test [Pass]: Both Passwords matches")
  else:
    failed_cases.append("Password Match Test [Fail]: Passwords do not match")
    

  if(any(True for i in password if i.isdigit())):
    one_digit=True
    passed_cases.append("Numeric Test [Pass]: Got one numeric Value")
  else:
    failed_cases.append("Numeric Test [Fail]: Got no numeric Value")

  if(any(True for i in password if i.isupper())):
    one_upper=True
    passed_cases.append("Upper Char Test [Pass]: Got one uppercase")
  else:
    failed_cases.append("Upper Char Test [Fail]: Got no uppercase character")

  if(any(True for i in password if i.islower())):
    one_lower=True
    passed_cases.append("Lower Char Test [Pass]: Got one lowercase")
  else:
    failed_cases.append("Lower Char Test [Fail]: Got no lowercase character")

  if(any(True for i in password if not i.isalnum())):
    one_special=True
    passed_cases.append("Special Char Test [Pass]: Got one Specialcase")
  else:
    failed_cases.append("Special Char Test [Fail]: Got no special character")
  
  if passed_cases:
    print("\nPassed Cases:")
    for case in passed_cases:
      print(case)


  if failed_cases:
    print("\nFailed Cases:")
    for case in failed_cases:
      print(case)
  

  print("-"*50)
  return password_match and one_digit and one_upper and one_lower and one_special and len_check


password:str = input("Enter a new Password: ")
confirm_password:str = input("Confirm new Password: ")


print("New Password Created Sucessfully" if(check_pass(password, confirm_password)) else "New Password Creation Failed  \nPlease Re-enter Password Satisifying all the requirements")
```

---

## 11. Array Practice

### 11.1 Two largest values

> **Question:** Find the two largest values in one pass.

```python
arr=[int(i) for i in input("Enter the array (space seperated)").split()]

fl,sl=arr[0],arr[1]

for i in range(1,len(arr)):
    if arr[i]>fl:
        sl=fl
        fl=arr[i]
    elif arr[i]>sl or sl==fl:
        sl=arr[i]
print(fl)
print(sl)
```

**Output:**

```text
Enter the array (space seperated) 10 10 20 1
20
10
```

---

### 11.2 Odd or even with bits

> **Question:** Check odd or even using bitwise AND.

```python
a=int(input())
print("Odd" if a&1 else "Even")
```

**Output:**

```text
 10
Even
```

---

### 11.3 k-th element from the top

> **Question:** Print the k-th element from the top of a stack.

```python
def k_top(stack,num):
    print(stack[-num])

stack=[int(i) for i in input().split()]
num=int(input("Enter top number"))
k_top(stack,num)
```

**Output:**

```text
 10 20 30 40 50
Enter top number 5
10
```

---

## 12. Patterns

### 12.1 Inverted triangle

> **Question:** Print an inverted star triangle.

```python
for i in range(4,0,-1):
    for j in range(i):
       print("*",end=" ")
    print("")
```

**Output:**

```text
* * * * 
* * * 
* * 
*
```

---

### 12.2 Right-aligned triangle

> **Question:** Print a right-aligned star triangle.

```python
for i in range(n:=int(input("Enter a number")),0,-1):
    for j in range(i):
        print(" ",end="")
    for k in range(n-i):
        print("*",end="")
    print()
```

**Output:**

```text
Enter a number 10
          
         *
        **
       ***
      ****
     *****
    ******
   *******
  ********
 *********
```

---

### 12.3 Centred pyramid

> **Question:** Print a right-aligned star triangle with spaces.

```python
for i in range(n:=int(input("Enter a number")),0,-1):
    for j in range(i):
        print(" ",end="")
    for k in range(n-i):
        print("*",end=" ")
    print()
```

**Output:**

```text
Enter a number 10
          
         * 
        * * 
       * * * 
      * * * * 
     * * * * * 
    * * * * * * 
   * * * * * * * 
  * * * * * * * * 
 * * * * * * * * *
```

---

### 12.4 Number pyramid

> **Question:** Print a centred number pyramid.

```python
n = int(input("Enter a number: "))

for i in range(1, n + 1):  
    
    for j in range(n - i):            
        print("  ", end="")
    for k in range(-(i - 1), i):      
        print(i - abs(k), end=" ")
    print()
```

**Output:**

```text
Enter a number:  5
        1 
      1 2 1 
    1 2 3 2 1 
  1 2 3 4 3 2 1 
1 2 3 4 5 4 3 2 1
```

---

### 12.5 Number triangle

> **Question:** Print rows of increasing numbers.

```python
n = int(input("Enter a number: "))

for i in range(1, n*2 + 1):
    if i<=n*2//2:
        for k in range(1,i):
            print(k,end=" ")
        print()
    else:
        for k in range(1,i):
            print(k,end=" ")
        print()
```

**Output:**

```text
Enter a number:  5

1 
1 2 
1 2 3 
1 2 3 4 
1 2 3 4 5 
1 2 3 4 5 6 
1 2 3 4 5 6 7 
1 2 3 4 5 6 7 8 
1 2 3 4 5 6 7 8 9
```

---

## 13. Data Structures

### 13.1 Stack

> **Question:** Implement a fixed-size stack with a menu.

```python
stack = []
while True:
    try:
        limit = int(input("Enter the maximum size (limit) of the stack: "))
        if limit <= 0:
            print("Limit must be greater than 0.")
            continue
        break
    except ValueError:
        print("Please enter a valid number.")

def push(val):
    if len(stack) >= limit:
        return False
    stack.append(val)
    return True

def pop():
    return stack.pop() if stack else None

def peek(pos):
    return stack[-pos] if stack else None

def update(pos, val):
    stack[-pos] = val

def show():
    return stack if stack else None


while True:
    print("""
1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit""")
    try:
        choice = int(input("Enter your choice (1-6): "))
    except ValueError:
        print("Please enter a valid number.")
        continue

    match choice:
        case 1:
            if len(stack) >= limit:
                print(f"Overflow: stack limit of {limit} reached, cannot push.")
            else:
                val = input("Enter the value: ")
                push(val)
                print(f"\nEntered value '{val}' has been successfully pushed to the stack.")
        case 2:
            element = pop()
            print(
                f"Popped element is {element}"
                if element is not None
                else "Underflow: no element to pop"
            )
        case 3:
            try:
                pos = int(input("Enter the position from top to display (1-based): "))
                if pos <= 0 or pos > len(stack):
                    print("Invalid position, try again.")
                else:
                    element = peek(pos)
                    print(f"\nPeek element from the stack is {element}")
            except ValueError:
                print("Please enter a valid number.")
        case 4:
            element = show()
            print(*element[::-1]) if element else print("Stack is empty, no elements to display.")
        case 5:
            val = input("Enter the new value: ")
            try:
                pos = int(input("Enter the position from top to update (1-based): "))
                if pos <= 0 or pos > len(stack):
                    print("Invalid position, try again.")
                else:
                    update(pos, val)
                    print("Stack updated successfully.")
            except ValueError:
                print("Please enter a valid number.")
        case 6:
            break
        case _:
            print("Enter a valid choice.")

print("Program execution ended.")
```

**Output:**

```text
Enter the maximum size (limit) of the stack:  5

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  1
Enter the value:  10

Entered value '10' has been successfully pushed to the stack.

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  5
Enter the new value:  10
Enter the position from top to update (1-based):  1
Stack updated successfully.

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  1
Enter the value:  50

Entered value '50' has been successfully pushed to the stack.

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  1
Enter the value:  30

Entered value '30' has been successfully pushed to the stack.

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  1
Enter the value:  50

Entered value '50' has been successfully pushed to the stack.

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  1
Enter the value:  60

Entered value '60' has been successfully pushed to the stack.

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  1
Overflow: stack limit of 5 reached, cannot push.

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  80
Enter a valid choice.

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  1
Overflow: stack limit of 5 reached, cannot push.

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  90
Enter a valid choice.

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  3
Enter the position from top to display (1-based):  1

Peek element from the stack is 60

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  2
Popped element is 60

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  2
Popped element is 50

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  4
30 50 10

1) Push
2) Pop
3) Peek
4) Show
5) Update
6) Exit
Enter your choice (1-6):  6
Program execution ended.
```

---

### 13.2 Circular queue

> **Question:** Implement a circular queue with a menu.

**Note:** dequeuing an empty queue prints `Popped None from the queue.`

```python
max_size = 5
cq = [None] * max_size
front, rear = -1, -1

def enqueue(val: int):
    global front, rear
   
    if (rear + 1) % max_size == front:
        return False
    if front == -1:
        front = 0
    rear = (rear + 1) % max_size
    cq[rear] = val
    return True

def dequeue():
    global front, rear
    if front == -1:
        return None
    val = cq[front]
    cq[front] = None
   
    if front == rear:
        front, rear = -1, -1
    else:
        front = (front + 1) % max_size
    return val

def peek():
    if front == -1 or cq[front] is None:
        return None
    return cq[front]


def show():
    if front == -1:
        print("Queue is empty.")
    else:
        print(f"Queue state: {list(cq)} | front={front}, rear={rear}")


def update(index: int, new_val: int):
    if 0 <= index < len(cq) and cq[index] is not None:
        cq[index] = new_val
        return True
    return False


while True:
    print("\n1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit")
    choice = input("Enter your choice (1-6): ").strip()

    if choice == "1":
        try:
            val = int(input("Enter integer value to push: "))
            if enqueue(val):
                print(f"Pushed {val} into the queue.")
            else:
                print("Queue is full! Cannot push.")
        except ValueError:
            print("Invalid input. Please enter an integer.")

    elif choice == "2":
        removed = dequeue()
        if removed is False:
            print("Queue is empty! Cannot pop.")
        else:
            print(f"Popped {removed} from the queue.")

    elif choice == "3":
        top = peek()
        if top is None:
            print("Queue is empty! Nothing to peek.")
        else:
            print(f"Front element: {top}")

    elif choice == "4":
        show()

    elif choice == "5":
        if front == -1:
            print("Queue is empty! Nothing to update.")
        else:
            try:
                show()
                idx = int(input(f"Enter index to update (0 to {len(cq) - 1}): "))
                new_val = int(input("Enter new integer value: "))
                if update(idx, new_val):
                    print("Value updated successfully.")
                else:
                    print("Invalid index or empty slot.")
            except ValueError:
                print("Invalid input. Please enter integers.")

    elif choice == "6":
        print("Exiting program.")
        break

    else:
        print("Invalid choice. Please select an option from 1 to 6.")
```

**Output:**

```text
1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit
Enter your choice (1-6):  1
Enter integer value to push:  10
Pushed 10 into the queue.

1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit
Enter your choice (1-6):  1
Enter integer value to push:  20
Pushed 20 into the queue.

1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit
Enter your choice (1-6):  1
Enter integer value to push:  30
Pushed 30 into the queue.

1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit
Enter your choice (1-6):  1
Enter integer value to push:  40
Pushed 40 into the queue.

1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit
Enter your choice (1-6):  1
Enter integer value to push:  50
Pushed 50 into the queue.

1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit
Enter your choice (1-6):  1
Enter integer value to push:  60
Queue is full! Cannot push.

1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit
Enter your choice (1-6):  4
Queue state: [10, 20, 30, 40, 50] | front=0, rear=4

1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit
Enter your choice (1-6):  2
Popped 10 from the queue.

1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit
Enter your choice (1-6):  4
Queue state: [None, 20, 30, 40, 50] | front=1, rear=4

1) Enqueue  2) Dequeue  3) Peek  4) Show  5) Update  6) Exit
Enter your choice (1-6):  6
Exiting program.
```

---

### 13.3 Linked list

> **Question:** Implement a singly linked list with a menu.

```python
class Node:
    def __init__(self, data):
        self.data = data  
        self.next = None  

class LinkedList:
    def __init__(self):
        self.head = None  

   
    def append(self, data):
        new_node = Node(data)
        if not self.head:
            self.head = new_node
            return
        current = self.head
        while current.next:
            current = current.next
        current.next = new_node

    def search_add_prev(self, data, target):
        if not self.head:
            return False

        if self.head.data == target:
            new_node = Node(data)
            new_node.next = self.head
            self.head = new_node
            return 

        

        prev = None
        current = self.head
        is_found = False

       
        while current:
            if current.data == target:
                is_found = True
                break
            prev = current
            current = current.next

        if is_found:
            new_node = Node(data)
            prev.next = new_node      
            new_node.next = current
            return True               
        else:
            print("Target not found!")
            return False
            
    def display(self):
        current = self.head
        while current:
            print(current.data, end=" -> ")
            current = current.next
        print("None")
        
    def reverse(self):
        if not self.head or not self.head.next:
            return
        
        prev = None
        current = self.head
        while current:
            nxt = current.next
            current.next = prev
            prev = current
            current = nxt
            
        self.head = prev
    
        
def main():
    LL=LinkedList()
    while True:
        print(f"""
        1. Add Data
        2. Display
        3. Add new Node through Data
        4. Reverse
        5. Exit
        """)
        choice=int(input("Enter your Choice (1-5)"))
        match(choice):
            case 1:
                data=int(input("Enter a data:"))
                LL.append(data)
                
            case 2:
                LL.display()
                
            case 3:
                target=int(input("Enter the value to be searched"))
                data=int(input("Enter the data"))
                LL.search_add_prev(data,target)
                print("Linked List After Updation")
                LL.display()
                
            case 4:
                LL.reverse()
                LL.display()
                
            case 5:
                print("Program Terminated")
                break
                
            case _:
                print("Enter a valid choice")
    
main()
```

**Output:**

```text
        1. Add Data
        2. Display
        3. Add new Node through Data
        4. Reverse
        5. Exit
        
Enter your Choice 6
Enter a valid choice

        1. Add Data
        2. Display
        3. Add new Node through Data
        4. Reverse
        5. Exit
        
Enter your Choice 5
```

---

## Author

**Sujeet Sahni**
