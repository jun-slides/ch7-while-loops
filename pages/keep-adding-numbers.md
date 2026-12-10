---
layout: quote
---

# Exercise: Keep Adding Numbers

Keeps asking the user to enter numbers and adds them up. Stops when they type "done" and prints the total.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/32c6eee5e127?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

Keep asking for numbers until user types done, and then finally print the total.


---
layout: quote
---

# Starting code

```python
print("Enter numbers to add up.")
print("Type 'done' when finished.")
print()

total = 0

# Use a while True loop
# Ask for input
# If input == "done": break
# Otherwise: if input is digit
    # convert to int and add to total

# Print the total
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
print("Enter numbers to add up.")
print("Type 'done' when finished.")
print()
```

```python {5}
print("Enter numbers to add up.")
print("Type 'done' when finished.")
print()

total = 0
```

```python {7-12}
print("Enter numbers to add up.")
print("Type 'done' when finished.")
print()

total = 0

while True:
    entry = input("> ")
    if entry == "done":
        break
    elif entry.isdigit():
        total += int(entry)
```

```python {14-15}
print("Enter numbers to add up.")
print("Type 'done' when finished.")
print()

total = 0

while True:
    entry = input("> ")
    if entry == "done":
        break
    elif entry.isdigit():
        total += int(entry)

print()
print(f"Total: {total}")
```

```python {*}
print("Enter numbers to add up.")
print("Type 'done' when finished.")
print()

total = 0

while True:
    entry = input("> ")
    if entry == "done":
        break
    elif entry.isdigit():
        total += int(entry)

print()
print(f"Total: {total}")
```
````


---
layout: quote
---

# Your turn

[TRY IT] Enter a few numbers then type "done".
