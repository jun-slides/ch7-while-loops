---
layout: quote
---

# Exercise: Times Table Drill

Quizzes the user on multiplication tables, tracks score, and keeps going until they choose to stop.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/6025bd0d5d32?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

Build a multiplication quiz that:

<v-clicks>

1. Asks a random multiplication question (e.g. "What is 7 x 8?")
2. Checks the user's answer and prints if it's correct
3. Tracks score (correct / total questions asked)
4. After each answer, asks if they want another question
5. Stops when they say no and shows their final score

</v-clicks>


---
layout: quote
---

# Starting code

```python
import random

score = 0
total = 0

print("=== Times Table Drill ===")
print("Answer the multiplication questions!\n")

# TODO-1: while True loop
    # TODO-2: Pick two random numbers between 2 and 12
    # TODO-3: Ask the question and get the answer (int input)
    # TODO-4: Check if correct, update score and total
    # TODO-5: Ask if they want to continue (yes/no)
    # TODO-6: If not "yes", break and show final score
```


---
layout: quote
zoom: 0.7
---

# Solution

````md magic-move {lines:true}
```python {*}
import random
```

```python {3-4}
import random

score = 0
total = 0
```

```python {6-7}
import random

score = 0
total = 0

print("=== Times Table Drill ===")
print("Answer the multiplication questions!\n")
```

```python {9-12}
import random

score = 0
total = 0

print("=== Times Table Drill ===")
print("Answer the multiplication questions!\n")

while True:
    a = random.randint(2, 10)
    b = random.randint(2, 10)
    result = a * b
```

```python {14-15}
import random

score = 0
total = 0

print("=== Times Table Drill ===")
print("Answer the multiplication questions!\n")

while True:
    a = random.randint(2, 10)
    b = random.randint(2, 10)
    result = a * b

    answer = int(input(f"What is {a} * {b}? "))
    total += 1
```

```python {17-21}
import random

score = 0
total = 0

print("=== Times Table Drill ===")
print("Answer the multiplication questions!\n")

while True:
    a = random.randint(2, 10)
    b = random.randint(2, 10)
    result = a * b

    answer = int(input(f"What is {a} * {b}? "))
    total += 1

    if answer == result:
        print("Correct!")
        score += 1
    else:
        print(f"Wrong! The answer was {result}.")
```

```python {23-25}
import random

score = 0
total = 0

print("=== Times Table Drill ===")
print("Answer the multiplication questions!\n")

while True:
    a = random.randint(2, 10)
    b = random.randint(2, 10)
    result = a * b

    answer = int(input(f"What is {a} * {b}? "))
    total += 1

    if answer == result:
        print("Correct!")
        score += 1
    else:
        print(f"Wrong! The answer was {result}.")

    again = input("Another question? (yes/no): ").lower()
    if again != "yes":
        break
```

```python {27}
import random

score = 0
total = 0

print("=== Times Table Drill ===")
print("Answer the multiplication questions!\n")

while True:
    a = random.randint(2, 10)
    b = random.randint(2, 10)
    result = a * b

    answer = int(input(f"What is {a} * {b}? "))
    total += 1

    if answer == result:
        print("Correct!")
        score += 1
    else:
        print(f"Wrong! The answer was {result}.")

    again = input("Another question? (yes/no): ").lower()
    if again != "yes":
        break

print(f"\nFinal score: {score}/{total}")
```

```python {*}
import random

score = 0
total = 0

print("=== Times Table Drill ===")
print("Answer the multiplication questions!\n")

while True:
    a = random.randint(2, 10)
    b = random.randint(2, 10)
    result = a * b

    answer = int(input(f"What is {a} * {b}? "))
    total += 1

    if answer == result:
        print("Correct!")
        score += 1
    else:
        print(f"Wrong! The answer was {result}.")

    again = input("Another question? (yes/no): ").lower()
    if again != "yes":
        break

print(f"\nFinal score: {score}/{total}")
```
````


---
layout: quote
---

# Your turn

[MODIFY] Add input validation for both answer and asking again.
