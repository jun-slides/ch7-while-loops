---
layout: quote
---

# Exercise: Number Guessing Game

The computer picks a random number and the player guesses it with high/low hints. Asks to play again after each round.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/5a66a8c92f09?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

```mermaid {scale: 0.7}
flowchart LR
    A["🎲 Pick random number\n1–100"] --> B["🤔 Player guesses"]
    B --> C{Correct?}
    C -->|Too low| D["📢 Give hint"]
    C -->|Too high| D
    D --> B
    C -->|"Yes!"| E["🎉 Show attempt count"]
    E --> F{"Play again?"}
    F -->|Yes| A
    F -->|No| G["👋 Goodbye"]
```


---
layout: quote
---

# Build the complete game

<v-clicks>

1. Computer picks a random number between 1 and 100
2. Player guesses. Computer says "Too high", "Too low", or "Correct!"
3. Count the number of attempts
4. After winning, ask if they want to play again

</v-clicks>

<v-click>

**Bonus:** Ask for difficulty first: easy (10 tries max) or hard (5 tries max)

</v-click>


---
layout: quote
zoom: 0.8
---

# Starting code

```python
import random

print("=== Number Guessing Game ===")

# Outer loop — play again?
while True:
    # TODO-1: Pick a random number between 1 and 100
    attempts = 0

    print("\nI'm thinking of a number between 1 and 100.")

    # TODO-2: Inner loop — keep guessing until correct
    while True:
        # TODO-3: Get guess (use int + input)
        # TODO-4: Increment attempts
        # TODO-5: If correct: print congratulations and break
        #         If too low: hint higher
        #         If too high: hint lower
        pass

    # TODO-6: Ask if they want to play again
    # If no: print goodbye and break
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

```python {3}
import random

max_attempts = 10
```

```python {5-9}
import random

max_attempts = 10

while True:
    attempt = 1
    print("I'm thinking of a number between 1 and 100, your job is to guess it.")
    num = random.randint(1, 100)
    gameloop = True
```

```python {11-12}
import random

max_attempts = 10

while True:
    attempt = 1
    print("I'm thinking of a number between 1 and 100, your job is to guess it.")
    num = random.randint(1, 100)
    gameloop = True

    while gameloop:
        guess = int(input(f"[{attempt}/{max_attempts}] Your guess "))
```

```python {14-22}
import random

max_attempts = 10

while True:
    attempt = 1
    print("I'm thinking of a number between 1 and 100, your job is to guess it.")
    num = random.randint(1, 100)
    gameloop = True

    while gameloop:
        guess = int(input(f"[{attempt}/{max_attempts}] Your guess "))

        if guess > num:
            print("Too high")
            attempt += 1
        elif guess < num:
            print("Too low")
            attempt += 1
        else:
            print(f"You got it in {attempt} attempts. 🎉🎉🎉")
            gameloop = False
```

```python {24-26}
import random

max_attempts = 10

while True:
    attempt = 1
    print("I'm thinking of a number between 1 and 100, your job is to guess it.")
    num = random.randint(1, 100)
    gameloop = True

    while gameloop:
        guess = int(input(f"[{attempt}/{max_attempts}] Your guess "))

        if guess > num:
            print("Too high")
            attempt += 1
        elif guess < num:
            print("Too low")
            attempt += 1
        else:
            print(f"You got it in {attempt} attempts. 🎉🎉🎉")
            gameloop = False

        if attempt > max_attempts:
            print(f"You lose, the number was: {num}")
            gameloop = False
```

```python {28-31}
import random

max_attempts = 10

while True:
    attempt = 1
    print("I'm thinking of a number between 1 and 100, your job is to guess it.")
    num = random.randint(1, 100)
    gameloop = True

    while gameloop:
        guess = int(input(f"[{attempt}/{max_attempts}] Your guess "))

        if guess > num:
            print("Too high")
            attempt += 1
        elif guess < num:
            print("Too low")
            attempt += 1
        else:
            print(f"You got it in {attempt} attempts. 🎉🎉🎉")
            gameloop = False

        if attempt > max_attempts:
            print(f"You lose, the number was: {num}")
            gameloop = False

    again = input("Do you want to play again? (y/n) ").lower()
    if again != 'y':
        print("Goodbye")
        break
```

```python {*}
import random

max_attempts = 10

while True:
    attempt = 1
    print("I'm thinking of a number between 1 and 100, your job is to guess it.")
    num = random.randint(1, 100)
    gameloop = True

    while gameloop:
        guess = int(input(f"[{attempt}/{max_attempts}] Your guess "))

        if guess > num:
            print("Too high")
            attempt += 1
        elif guess < num:
            print("Too low")
            attempt += 1
        else:
            print(f"You got it in {attempt} attempts. 🎉🎉🎉")
            gameloop = False

        if attempt > max_attempts:
            print(f"You lose, the number was: {num}")
            gameloop = False

    again = input("Do you want to play again? (y/n) ").lower()
    if again != 'y':
        print("Goodbye")
        break
```
````


---
layout: quote
zoom: 0.7
---

# Solution 2

````md magic-move {lines:true}
```python {*}
import random
```

```python {3-4}
import random

print("=== Number Guessing Game ===")
max_attempts = 10
```

```python {6-7}
import random

print("=== Number Guessing Game ===")
max_attempts = 10

while True:
    secret = random.randint(1, 100)
```

```python {9-10}
import random

print("=== Number Guessing Game ===")
max_attempts = 10

while True:
    secret = random.randint(1, 100)

    print(f"\nI'm thinking of a number between 1 and 100, can you guess it?")
    print(f"You have {max_attempts} guesses.")
```

```python {12-14}
import random

print("=== Number Guessing Game ===")
max_attempts = 10

while True:
    secret = random.randint(1, 100)

    print(f"\nI'm thinking of a number between 1 and 100, can you guess it?")
    print(f"You have {max_attempts} guesses.")

    attempts = 1
    while attempts <= max_attempts:
        guess = int(input(f"Your guess #{attempts}: "))
```

```python {16-22}
import random

print("=== Number Guessing Game ===")
max_attempts = 10

while True:
    secret = random.randint(1, 100)

    print(f"\nI'm thinking of a number between 1 and 100, can you guess it?")
    print(f"You have {max_attempts} guesses.")

    attempts = 1
    while attempts <= max_attempts:
        guess = int(input(f"Your guess #{attempts}: "))

        if guess == secret:
            print(f"🎉  Correct! You got it in {attempts} attempt(s).")
            break
        elif guess < secret:
            print("Too low! Try higher.")
        else:
            print("Too high! Try lower.")
```

```python {24}
import random

print("=== Number Guessing Game ===")
max_attempts = 10

while True:
    secret = random.randint(1, 100)

    print(f"\nI'm thinking of a number between 1 and 100, can you guess it?")
    print(f"You have {max_attempts} guesses.")

    attempts = 1
    while attempts <= max_attempts:
        guess = int(input(f"Your guess #{attempts}: "))

        if guess == secret:
            print(f"🎉  Correct! You got it in {attempts} attempt(s).")
            break
        elif guess < secret:
            print("Too low! Try higher.")
        else:
            print("Too high! Try lower.")

        attempts += 1
```

```python {26-29}
import random

print("=== Number Guessing Game ===")
max_attempts = 10

while True:
    secret = random.randint(1, 100)

    print(f"\nI'm thinking of a number between 1 and 100, can you guess it?")
    print(f"You have {max_attempts} guesses.")

    attempts = 1
    while attempts <= max_attempts:
        guess = int(input(f"Your guess #{attempts}: "))

        if guess == secret:
            print(f"🎉  Correct! You got it in {attempts} attempt(s).")
            break
        elif guess < secret:
            print("Too low! Try higher.")
        else:
            print("Too high! Try lower.")

        attempts += 1

    again = input("\nPlay again? (yes/no): ").lower()
    if again != "yes":
        print("Thanks for playing! Goodbye.")
        break
```

```python {*}
import random

print("=== Number Guessing Game ===")
max_attempts = 10

while True:
    secret = random.randint(1, 100)

    print(f"\nI'm thinking of a number between 1 and 100, can you guess it?")
    print(f"You have {max_attempts} guesses.")

    attempts = 1
    while attempts <= max_attempts:
        guess = int(input(f"Your guess #{attempts}: "))

        if guess == secret:
            print(f"🎉  Correct! You got it in {attempts} attempt(s).")
            break
        elif guess < secret:
            print("Too low! Try higher.")
        else:
            print("Too high! Try lower.")

        attempts += 1

    again = input("\nPlay again? (yes/no): ").lower()
    if again != "yes":
        print("Thanks for playing! Goodbye.")
        break
```
````
