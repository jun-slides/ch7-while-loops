---
layout: quote
---

# Project: Math Drill

A math quiz that asks random arithmetic questions (addition, subtraction, multiplication). The player has 3 lives: a wrong answer costs a life. The game ends when lives run out, and the final score is shown.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/85a664f59835?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.9
---

# Requirements

<v-clicks>

1. Pick two random numbers and a random operator (`+`, `-`, `*`).
2. For subtraction, make sure the result is always positive (swap the numbers if needed).
3. Ask the player for their answer. Validate that it's a number before accepting it.
4. If correct, print "Correct!" and increase the score.
5. If wrong, deduct a life and tell the player the right answer.
6. Keep going until lives reach 0, then print the final score.

</v-clicks>


---
layout: quote
zoom: 0.62
---

# Solution

````md magic-move {lines:true}
```python {*}
import random
```

```python {3-4}
import random

score = 0
lives = 3
```

```python {6-8}
import random

score = 0
lives = 3

print("=== Math Drill ===")
print("Answer the math questions!")
print(f"You have {lives} lives\n")
```

```python {10-14}
import random

score = 0
lives = 3

print("=== Math Drill ===")
print("Answer the math questions!")
print(f"You have {lives} lives\n")

while lives > 0:
    # get 2 random numbers and a random operation
    a = random.randint(2, 12)
    b = random.randint(2, 12)
    op = random.choice(['+', '*', '-'])
```

```python {16-18}
import random

score = 0
lives = 3

print("=== Math Drill ===")
print("Answer the math questions!")
print(f"You have {lives} lives\n")

while lives > 0:
    # get 2 random numbers and a random operation
    a = random.randint(2, 12)
    b = random.randint(2, 12)
    op = random.choice(['+', '*', '-'])

    # For subtraction, keep the result positive
    if op == '-' and b > a:
        a, b = b, a
```

```python {20-26}
import random

score = 0
lives = 3

print("=== Math Drill ===")
print("Answer the math questions!")
print(f"You have {lives} lives\n")

while lives > 0:
    # get 2 random numbers and a random operation
    a = random.randint(2, 12)
    b = random.randint(2, 12)
    op = random.choice(['+', '*', '-'])

    # For subtraction, keep the result positive
    if op == '-' and b > a:
        a, b = b, a

    # based on the operation, perform the calculation
    if op == '+':
        result = a + b
    elif op == '*':
        result = a * b
    elif op == '-':
        result = a - b
```

```python {28}
import random

score = 0
lives = 3

print("=== Math Drill ===")
print("Answer the math questions!")
print(f"You have {lives} lives\n")

while lives > 0:
    # get 2 random numbers and a random operation
    a = random.randint(2, 12)
    b = random.randint(2, 12)
    op = random.choice(['+', '*', '-'])

    # For subtraction, keep the result positive
    if op == '-' and b > a:
        a, b = b, a

    # based on the operation, perform the calculation
    if op == '+':
        result = a + b
    elif op == '*':
        result = a * b
    elif op == '-':
        result = a - b

    print(f"What is {a} {op} {b}?")
```

```python {30-35}
import random

score = 0
lives = 3

print("=== Math Drill ===")
print("Answer the math questions!")
print(f"You have {lives} lives\n")

while lives > 0:
    # get 2 random numbers and a random operation
    a = random.randint(2, 12)
    b = random.randint(2, 12)
    op = random.choice(['+', '*', '-'])

    # For subtraction, keep the result positive
    if op == '-' and b > a:
        a, b = b, a

    # based on the operation, perform the calculation
    if op == '+':
        result = a + b
    elif op == '*':
        result = a * b
    elif op == '-':
        result = a - b

    print(f"What is {a} {op} {b}?")

    # input validation loop
    while True:
        answer = input("> ")
        if answer.isdecimal():
            answer = int(answer)
            break
```

```python {37-45}
import random

score = 0
lives = 3

print("=== Math Drill ===")
print("Answer the math questions!")
print(f"You have {lives} lives\n")

while lives > 0:
    # get 2 random numbers and a random operation
    a = random.randint(2, 12)
    b = random.randint(2, 12)
    op = random.choice(['+', '*', '-'])

    # For subtraction, keep the result positive
    if op == '-' and b > a:
        a, b = b, a

    # based on the operation, perform the calculation
    if op == '+':
        result = a + b
    elif op == '*':
        result = a * b
    elif op == '-':
        result = a - b

    print(f"What is {a} {op} {b}?")

    # input validation loop
    while True:
        answer = input("> ")
        if answer.isdecimal():
            answer = int(answer)
            break

    # giving feedback based on the input, correct or wrong
    if answer == result:
        print("Correct!\n")
        score += 1
    else:
        lives -= 1
        print(f"Wrong! The answer was {result}.")
        if lives > 0:
            print(f"You lost a life, you have {lives} left.\n")
```

```python {47}
import random

score = 0
lives = 3

print("=== Math Drill ===")
print("Answer the math questions!")
print(f"You have {lives} lives\n")

while lives > 0:
    # get 2 random numbers and a random operation
    a = random.randint(2, 12)
    b = random.randint(2, 12)
    op = random.choice(['+', '*', '-'])

    # For subtraction, keep the result positive
    if op == '-' and b > a:
        a, b = b, a

    # based on the operation, perform the calculation
    if op == '+':
        result = a + b
    elif op == '*':
        result = a * b
    elif op == '-':
        result = a - b

    print(f"What is {a} {op} {b}?")

    # input validation loop
    while True:
        answer = input("> ")
        if answer.isdecimal():
            answer = int(answer)
            break

    # giving feedback based on the input, correct or wrong
    if answer == result:
        print("Correct!\n")
        score += 1
    else:
        lives -= 1
        print(f"Wrong! The answer was {result}.")
        if lives > 0:
            print(f"You lost a life, you have {lives} left.\n")

print(f"\nFinal score: {score}")
```

```python {*}
import random

score = 0
lives = 3

print("=== Math Drill ===")
print("Answer the math questions!")
print(f"You have {lives} lives\n")

while lives > 0:
    # get 2 random numbers and a random operation
    a = random.randint(2, 12)
    b = random.randint(2, 12)
    op = random.choice(['+', '*', '-'])

    # For subtraction, keep the result positive
    if op == '-' and b > a:
        a, b = b, a

    # based on the operation, perform the calculation
    if op == '+':
        result = a + b
    elif op == '*':
        result = a * b
    elif op == '-':
        result = a - b

    print(f"What is {a} {op} {b}?")

    # input validation loop
    while True:
        answer = input("> ")
        if answer.isdecimal():
            answer = int(answer)
            break

    # giving feedback based on the input, correct or wrong
    if answer == result:
        print("Correct!\n")
        score += 1
    else:
        lives -= 1
        print(f"Wrong! The answer was {result}.")
        if lives > 0:
            print(f"You lost a life, you have {lives} left.\n")

print(f"\nFinal score: {score}")
```
````
