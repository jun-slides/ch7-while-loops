---
layout: quote
---

# Input validation

`while True` is the standard way to keep asking until the user gives valid input:

```python
while True:
    age = input("Enter your age: ")
    if age.isdigit():
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

<v-click>

[TRY IT] Try entering "abc" first, then a real age.

</v-click>


---
layout: quote
---

# What happens with a bad input

Say the user types `abc`:

````md magic-move {lines:true}
```python {*|2}
while True:
    age = input("Enter your age: ")
    if age.isdigit():
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

```python {2|3}
while True:
    age = 'abc'
    if age.isdigit():
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

```python {3}
while True:
    age = 'abc'
    if 'abc'.isdigit():
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

```python {3|6}
while True:
    age = 'abc'
    if False:
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

```python {6|2}
while True:
    age = 'abc'
    if False:
        age = int(age)
        break
    print("Please enter a number!")   # Please enter a number!

print(f"Next year you will be {age + 1} years old.")
```

```python {*}
while True:
    age = input("Enter your age: ")
    if age.isdigit():
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

````


---
layout: quote
---

# What happens with a good input

Say the user types `20`:

````md magic-move {lines:true}
```python {*|2}
while True:
    age = input("Enter your age: ")
    if age.isdigit():
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

```python {2|3}
while True:
    age = '20'
    if age.isdigit():
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

```python {3}
while True:
    age = '20'
    if '20'.isdigit():
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

```python {3|4}
while True:
    age = '20'
    if True:
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

```python {4}
while True:
    age = '20'
    if True:
        age = int('20')
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

```python {4|5|8}
while True:
    age = '20'
    if True:
        age = 20
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

```python {8}
while True:
    age = '20'
    if True:
        age = 20
        break
    print("Please enter a number!")

print(f"Next year you will be {20 + 1} years old.")
```

```python {8}
while True:
    age = '20'
    if True:
        age = 20
        break
    print("Please enter a number!")

print(f"Next year you will be {21} years old.")
```

```python {*}
while True:
    age = input("Enter your age: ")
    if age.isdigit():
        age = int(age)
        break
    print("Please enter a number!")

print(f"Next year you will be {age + 1} years old.")
```

````


---
layout: quote
---

# Accepting only specific values

```python
while True:
    direction = input("Which way? (north/south/east/west): ").lower()
    if direction in ["north", "south", "east", "west"]:
        break
    print("Please enter north, south, east, or west.")

print(f"Heading {direction}!")
```

<v-click>

[TRY IT] Try invalid inputs first to see the validation in action.

</v-click>


---
layout: quote
---

# How the direction check works

Say the user types `North`:

````md magic-move {lines:true}
```python {*|2}
while True:
    direction = input("Which way? (north/south/east/west): ").lower()
    if direction in ["north", "south", "east", "west"]:
        break
    print("Please enter north, south, east, or west.")

print(f"Heading {direction}!")
```

```python {2}
while True:
    direction = 'North'.lower()
    if direction in ["north", "south", "east", "west"]:
        break
    print("Please enter north, south, east, or west.")

print(f"Heading {direction}!")
```

```python {2|3}
while True:
    direction = 'north'
    if direction in ["north", "south", "east", "west"]:
        break
    print("Please enter north, south, east, or west.")

print(f"Heading {direction}!")
```

```python {3}
while True:
    direction = 'north'
    if 'north' in ["north", "south", "east", "west"]:
        break
    print("Please enter north, south, east, or west.")

print(f"Heading {direction}!")
```

```python {3|4|7}
while True:
    direction = 'north'
    if True:
        break
    print("Please enter north, south, east, or west.")

print(f"Heading {direction}!")
```

```python {7}
while True:
    direction = 'north'
    if True:
        break
    print("Please enter north, south, east, or west.")

print(f"Heading north!")
```

```python {*}
while True:
    direction = input("Which way? (north/south/east/west): ").lower()
    if direction in ["north", "south", "east", "west"]:
        break
    print("Please enter north, south, east, or west.")

print(f"Heading {direction}!")
```

````
