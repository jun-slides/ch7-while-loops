---
layout: quote
---

# Exercise: Movie Tickets

Asks for ages in a loop and prints the right ticket price. Uses an `active` flag to control the loop.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/c00eedece906?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Ticket prices

<v-clicks>

- Under 3 years old: **free**
- 3–11 years old: **&#36;10**
- 12 or over: **&#36;15**

</v-clicks>


---
layout: quote
---

# Instructions

<v-clicks>

1. Set `active = True` and use `while active:`.
2. Ask for an age.
3. If number is typed, convert to `int` and print the right ticket price.
4. Otherwise, if `quit` is typed then set `active` to `False`

</v-clicks>


---
layout: quote
---

# Expected output

```text
Enter your age (or 'quit' to stop): 2
Admission for you is free!
Enter your age (or 'quit' to stop): 8
Admission is $10.
Enter your age (or 'quit' to stop): 45
Admission is $15.
Enter your age (or 'quit' to stop): quit
```


---
layout: quote
zoom: 0.9
---

# Solution

````md magic-move {lines:true}
```python {*}
active = True
```

```python {3-12}
active = True

while active:
    age = input("Enter your age (or 'quit' to stop): ")
    if age.isdigit() and int(age) >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")
```

```python {14-15}
active = True

while active:
    age = input("Enter your age (or 'quit' to stop): ")
    if age.isdigit() and int(age) >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {*}
active = True

while active:
    age = input("Enter your age (or 'quit' to stop): ")
    if age.isdigit() and int(age) >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```
````


---
layout: quote
zoom: 0.9
---

# How the age check works

Say the user types `8`:

````md magic-move {lines:true}
```python {*|4}
active = True

while active:
    age = input("Enter your age (or 'quit' to stop): ")
    if age.isdigit() and int(age) >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {4|5}
active = True

while active:
    age = '8'
    if age.isdigit() and int(age) >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {5}
active = True

while active:
    age = '8'
    if '8'.isdigit() and int(age) >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {5}
active = True

while active:
    age = '8'
    if True and int(age) >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {5}
active = True

while active:
    age = '8'
    if True and int('8') >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {5}
active = True

while active:
    age = '8'
    if True and 8 >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {5}
active = True

while active:
    age = '8'
    if True and True:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {5|6}
active = True

while active:
    age = '8'
    if True:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {6}
active = True

while active:
    age = '8'
    if True:
        age = int('8')
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {6|7}
active = True

while active:
    age = '8'
    if True:
        age = 8
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {7}
active = True

while active:
    age = '8'
    if True:
        age = 8
        if 8 < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {7|9}
active = True

while active:
    age = '8'
    if True:
        age = 8
        if False:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {9}
active = True

while active:
    age = '8'
    if True:
        age = 8
        if False:
            print("Your entry is free")
        elif 8 < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {9|10}
active = True

while active:
    age = '8'
    if True:
        age = 8
        if False:
            print("Your entry is free")
        elif True:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {10}
active = True

while active:
    age = '8'
    if True:
        age = 8
        if False:
            print("Your entry is free")
        elif True:
            print(f"Your price is $10")   # Your price is $10
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

```python {*}
active = True

while active:
    age = input("Enter your age (or 'quit' to stop): ")
    if age.isdigit() and int(age) >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```

````


---
layout: quote
---

# Your turn

[TRY IT] Try a few different ages, then type 'quit'.

<v-click>

[MODIFY] Add input validation: if the user types something that isn't a number or 'quit', print a helpful message instead of crashing.

</v-click>
