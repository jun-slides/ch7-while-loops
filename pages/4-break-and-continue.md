---
layout: quote
---

# break and continue

Sometimes you need more direct control over the loop. Two keywords give you this:

<v-clicks>

- `break`: exit the loop immediately, regardless of the condition
- `continue`: skip the rest of this iteration, jump back to the top

</v-clicks>


---
layout: quote
---

# break: exit immediately

```python
while True:
    answer = input("Type 'quit' to exit: ")
    if answer == "quit":
        print("Goodbye!")
        break  # Exit the loop
    print(f"You typed: {answer}")
```


---
layout: quote
---

# Tracing break

Say the user types `quit`:

````md magic-move {lines:true}
```python {*|2}
while True:
    answer = input("Type 'quit' to exit: ")
    if answer == "quit":
        print("Goodbye!")
        break  # Exit the loop
    print(f"You typed: {answer}")
```

```python {2|3}
while True:
    answer = 'quit'
    if answer == "quit":
        print("Goodbye!")
        break  # Exit the loop
    print(f"You typed: {answer}")
```

```python {3}
while True:
    answer = 'quit'
    if 'quit' == "quit":
        print("Goodbye!")
        break  # Exit the loop
    print(f"You typed: {answer}")
```

```python {3|4}
while True:
    answer = 'quit'
    if True:
        print("Goodbye!")
        break  # Exit the loop
    print(f"You typed: {answer}")
```

```python {4|5}
while True:
    answer = 'quit'
    if True:
        print("Goodbye!")   # Goodbye!
        break  # Exit the loop
    print(f"You typed: {answer}")
```

```python {*}
while True:
    answer = input("Type 'quit' to exit: ")
    if answer == "quit":
        print("Goodbye!")
        break  # Exit the loop
    print(f"You typed: {answer}")
```

````


---
layout: quote
---

# When to use break

<v-clicks>

- When the exit condition is checked in the middle of the loop
- When input validation needs to run before you can evaluate the condition

</v-clicks>


---
layout: quote
---

# continue: skip and keep going

While `break` exits the loop entirely, `continue` skips the rest of the current iteration and jumps back to the top:

```python {*|4|5|6|3}
count = 0

while count < 10:
    count += 1
    if count % 2 == 0:
        continue  # skip even numbers
    print(count)
```

<v-click>

[PREDICT] What will this print?

</v-click>


---
layout: quote
---

# break vs continue: the difference

<table>
  <thead>
    <tr><th>Keyword</th><th>What it does</th><th>Loop continues?</th></tr>
  </thead>
  <tbody>
    <tr v-click><td><code>break</code></td><td>Exits the loop completely</td><td>No — loop is done</td></tr>
    <tr v-click><td><code>continue</code></td><td>Skips current iteration, jumps back to condition check</td><td>Yes — loop keeps going</td></tr>
  </tbody>
</table>
