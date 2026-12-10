---
layout: quote
zoom: 0.9
---

# while True: a common pattern

You will see `while True:` everywhere in real Python code. Now that you know the three patterns, you can choose the right tool for the job:

```python {*|1-3|5-8|10-14}
# Pattern 1: condition in the while — most explicit, great for simple loops
while message != 'quit':
    message = input(prompt)

# Pattern 2: flag — great when multiple things can stop the loop
active = True
while active:
    pass

# Pattern 3: while True + break — useful when the exit condition is mid-loop
while True:
    pass
    if something:
        break
```


---
layout: quote
---

# When while True is the right choice

<v-clicks>

- The exit condition is in the middle of the loop, not at the top
- Multiple different conditions could stop the loop
- Input validation loops (ask, check, ask again) fit naturally here

</v-clicks>
