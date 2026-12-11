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

# Solution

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
