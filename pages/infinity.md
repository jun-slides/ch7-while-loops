---
layout: quote
---

# Exercise: Infinity

A loop that never ends, until you force it to stop.


---
layout: quote
---

# Instructions

Write a loop that runs forever. Run it, then stop it with **Ctrl+C**.

<v-click>

**Bonus:** write all three versions of an infinite loop:

</v-click>

<v-clicks>

1. `while True:`
2. A flag version that never sets the flag to `False`
3. A condition version where the condition is always `True`

</v-clicks>


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
# Version 1: while True
while True:
    print("This loop never ends!")
```

```python {5-8}
# Version 1: while True
while True:
    print("This loop never ends!")

# Version 2: flag that never changes
active = True
while active:
    print("Still going...")
```

```python {10-14}
# Version 1: while True
while True:
    print("This loop never ends!")

# Version 2: flag that never changes
active = True
while active:
    print("Still going...")

# Version 3: condition always True
count = 1
while count > 0:
    print(f"Count: {count}")
    count += 1
```

```python {*}
# Version 1: while True
while True:
    print("This loop never ends!")

# Version 2: flag that never changes
active = True
while active:
    print("Still going...")

# Version 3: condition always True
count = 1
while count > 0:
    print(f"Count: {count}")
    count += 1
```
````


---
layout: quote
---

# Your turn

[TRY IT] Run any of these and press **Ctrl+C** to stop it.

<v-click>

[QUESTION] What does `KeyboardInterrupt` mean? When might an infinite loop be intentional in a real program?

</v-click>
