---
layout: quote
---

# Exercise: Number Validator

Asks the user to enter a number within a valid range. Keeps asking until they give a valid integer between 1 and 10.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/f57d0be0869c?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-clicks>

1. Ask the user to enter a number between 1 and 10.
2. First check it is actually a number: use `.isdigit()`.
3. If it is a number, convert it to an integer and check it is in the range 1–10.
4. If both checks pass, break out of the loop.
5. If either check fails, print a helpful error and ask again.

</v-clicks>


---
layout: quote
---

# Expected output

```text
Enter a number between 1 and 10: abc
That's not a number. Try again.
Enter a number between 1 and 10: 15
That's out of range.
Enter a number between 1 and 10: 7
You entered: 7
```


---
layout: quote
---

# Starting code

```python
# Step 1: Use a while True loop
# Step 2: Ask for a number between 1 and 10
# Step 3: Check if it is a digit (.isdigit())
#         If yes: convert to int and check the range (1–10)
# Step 4: If in range then break the loop
#         otherwise print "out of range"


print(f"You entered: {number}")
```


---
layout: quote
---

# Solution 1

````md magic-move {lines:true}
```python {*}
while True:
    number = input("Enter a number between 1 and 10: ")
```

```python {4-11}
while True:
    number = input("Enter a number between 1 and 10: ")

    if number.isdigit():    # got a number,
        number = int(number)
        if 1 <= number <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")
```

```python {13}
while True:
    number = input("Enter a number between 1 and 10: ")

    if number.isdigit():    # got a number,
        number = int(number)
        if 1 <= number <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```

```python {*}
while True:
    number = input("Enter a number between 1 and 10: ")

    if number.isdigit():    # got a number,
        number = int(number)
        if 1 <= number <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```
````


---
layout: quote
---

# How the validation works

Say the user types `15`:

````md magic-move {lines:true}
```python {*|2}
while True:
    number = input("Enter a number between 1 and 10: ")

    if number.isdigit():    # got a number,
        number = int(number)
        if 1 <= number <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```

```python {2|4}
while True:
    number = '15'

    if number.isdigit():    # got a number,
        number = int(number)
        if 1 <= number <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```

```python {4}
while True:
    number = '15'

    if '15'.isdigit():    # got a number,
        number = int(number)
        if 1 <= number <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```

```python {4|5}
while True:
    number = '15'

    if True:    # got a number,
        number = int(number)
        if 1 <= number <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```

```python {5}
while True:
    number = '15'

    if True:    # got a number,
        number = int('15')
        if 1 <= number <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```

```python {5|6}
while True:
    number = '15'

    if True:    # got a number,
        number = 15
        if 1 <= number <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```

```python {6}
while True:
    number = '15'

    if True:    # got a number,
        number = 15
        if 1 <= 15 <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```

```python {6|9}
while True:
    number = '15'

    if True:    # got a number,
        number = 15
        if False: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```

```python {*}
while True:
    number = input("Enter a number between 1 and 10: ")

    if number.isdigit():    # got a number,
        number = int(number)
        if 1 <= number <= 10: # now need to check the valid range
            break  # done, we can break the loop
        else:
            print("Number out of range. ")
    else:
        print("That's not a number. Try again.")

print(f"You entered: {number}")
```

````


---
layout: quote
---

# Solution 2

````md magic-move {lines:true}
```python {*}
number = None
```

```python {3-4}
number = None

while True:
    entry = input("Enter a number between 1 and 10: ")
```

```python {6-8}
number = None

while True:
    entry = input("Enter a number between 1 and 10: ")

    if not entry.isdigit():
        print("That's not a number. Try again.")
        continue
```

```python {10}
number = None

while True:
    entry = input("Enter a number between 1 and 10: ")

    if not entry.isdigit():
        print("That's not a number. Try again.")
        continue

    number = int(entry)
```

```python {12-15}
number = None

while True:
    entry = input("Enter a number between 1 and 10: ")

    if not entry.isdigit():
        print("That's not a number. Try again.")
        continue

    number = int(entry)

    if number >= 1 and number <= 10:
        break
    else:
        print('Number out of range')
```

```python {17}
number = None

while True:
    entry = input("Enter a number between 1 and 10: ")

    if not entry.isdigit():
        print("That's not a number. Try again.")
        continue

    number = int(entry)

    if number >= 1 and number <= 10:
        break
    else:
        print('Number out of range')

print(f"You entered: {number}")
```

```python {*}
number = None

while True:
    entry = input("Enter a number between 1 and 10: ")

    if not entry.isdigit():
        print("That's not a number. Try again.")
        continue

    number = int(entry)

    if number >= 1 and number <= 10:
        break
    else:
        print('Number out of range')

print(f"You entered: {number}")
```
````


---
layout: quote
---

# Your turn

[TRY IT] Try letters, decimals, negatives, and numbers outside the range.

<v-click>

[QUESTION] Why do we check `.isdigit()` before converting to `int()`?

</v-click>

<v-click>

[MODIFY] Instead of typing the lower and upper limit directly in the loop, we can extract them into variables and generalize the logic?

</v-click>
