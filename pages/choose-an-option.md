---
layout: quote
---

# Exercise: Choose an Option

Asks the user to pick a difficulty level from a fixed list. Rejects anything that isn't on the list.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/90629c347e10?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-clicks>

1. Define a list of valid options: `"easy"`, `"medium"`, `"hard"`.
2. Show the options to the user.
3. Keep asking until they type one of the valid options (case-insensitive).
4. If their input is not in the list, print the valid options and ask again.
5. Once valid input is received, print a confirmation and stop.

</v-clicks>


---
layout: quote
---

# Expected output 1

```text
Choose a difficulty: easy, medium, hard
Your choice: EASY

You chose: easy
```


---
layout: quote
---

# Expected output 2

```text
Choose a difficulty: easy, medium, hard
Your choice: extreme
Invalid choice. Options are: easy, medium, hard
Your choice: hard

You chose: hard
```


---
layout: quote
---

# Starting code

```python
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

# TODO: create a while True loop and then ask for input 

    # TODO: If choice is in options — break
    # TODO: Otherwise — print the valid options and ask again

print(f"\nYou chose: {choice}")
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
options = ["easy", "medium", "hard"]
```

```python {3}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")
```

```python {5-6}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = input("Your choice: ").lower()
```

```python {8-9}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = input("Your choice: ").lower()

    if choice in options:
        break
```

```python {11}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = input("Your choice: ").lower()

    if choice in options:
        break

    print(f"Invalid choice. Options are: {', '.join(options)}")
```

```python {13}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = input("Your choice: ").lower()

    if choice in options:
        break

    print(f"Invalid choice. Options are: {', '.join(options)}")

print(f"\nYou chose: {choice}")
```

```python {*}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = input("Your choice: ").lower()

    if choice in options:
        break

    print(f"Invalid choice. Options are: {', '.join(options)}")

print(f"\nYou chose: {choice}")
```
````


---
layout: quote
---

# How the choice check works

Say the user types `EASY`:

````md magic-move {lines:true}
```python {*|6}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = input("Your choice: ").lower()

    if choice in options:
        break

    print(f"Invalid choice. Options are: {', '.join(options)}")

print(f"\nYou chose: {choice}")
```

```python {6}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = 'EASY'.lower()

    if choice in options:
        break

    print(f"Invalid choice. Options are: {', '.join(options)}")

print(f"\nYou chose: {choice}")
```

```python {6|8}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = 'easy'

    if choice in options:
        break

    print(f"Invalid choice. Options are: {', '.join(options)}")

print(f"\nYou chose: {choice}")
```

```python {8}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = 'easy'

    if 'easy' in options:
        break

    print(f"Invalid choice. Options are: {', '.join(options)}")

print(f"\nYou chose: {choice}")
```

```python {8}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = 'easy'

    if 'easy' in ["easy", "medium", "hard"]:
        break

    print(f"Invalid choice. Options are: {', '.join(options)}")

print(f"\nYou chose: {choice}")
```

```python {8|9}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = 'easy'

    if True:
        break

    print(f"Invalid choice. Options are: {', '.join(options)}")

print(f"\nYou chose: {choice}")
```

```python {*}
options = ["easy", "medium", "hard"]

print(f"Choose a difficulty: {', '.join(options)}")

while True:
    choice = input("Your choice: ").lower()

    if choice in options:
        break

    print(f"Invalid choice. Options are: {', '.join(options)}")

print(f"\nYou chose: {choice}")
```

````


---
layout: quote
---

# Your turn

[TRY IT] Try invalid options, mixed case, and then a valid choice.

<v-click>

[MODIFY] Store the valid options in a variable so you only have to update one place if the options change.

</v-click>
