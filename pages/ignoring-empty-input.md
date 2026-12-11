---
layout: quote
---

# Exercise: Ignoring Empty Input

Asks the user to type something. Keeps asking if they press Enter without typing anything, and stops when they type `"quit"`.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/0ece98c1b077?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-clicks>

1. Print a prompt telling the user to type something or `"quit"` to exit.
2. In a loop, ask for input.
3. If the input is empty (just Enter), print a reminder and ask again.
4. If the input is `"quit"` (case-insensitive), print `"Bye bye!"` and stop.
5. Otherwise, echo back what they typed: `"You typed: ..."`.

</v-clicks>




---
layout: quote
---

# Solution


```python 
print("Type something (or 'quit' to exit)")

while True:
    user_input = input("> ")

    if user_input.lower() == "quit":
        print("Bye bye!")
        break

    if user_input:
        print(f"You typed: {user_input}")
```


---
layout: quote
---

# Why an empty string is False

Say the user just presses Enter:

````md magic-move {lines:true}
```python {*|4}
print("Type something (or 'quit' to exit)")

while True:
    user_input = input("> ")

    if user_input.lower() == "quit":
        print("Bye bye!")
        break

    if user_input:
        print(f"You typed: {user_input}")
```

```python {4|6}
print("Type something (or 'quit' to exit)")

while True:
    user_input = ''

    if user_input.lower() == "quit":
        print("Bye bye!")
        break

    if user_input:
        print(f"You typed: {user_input}")
```

```python {6}
print("Type something (or 'quit' to exit)")

while True:
    user_input = ''

    if ''.lower() == "quit":
        print("Bye bye!")
        break

    if user_input:
        print(f"You typed: {user_input}")
```

```python {6}
print("Type something (or 'quit' to exit)")

while True:
    user_input = ''

    if '' == "quit":
        print("Bye bye!")
        break

    if user_input:
        print(f"You typed: {user_input}")
```

```python {6|10}
print("Type something (or 'quit' to exit)")

while True:
    user_input = ''

    if False:
        print("Bye bye!")
        break

    if user_input:
        print(f"You typed: {user_input}")
```

```python {10}
print("Type something (or 'quit' to exit)")

while True:
    user_input = ''

    if False:
        print("Bye bye!")
        break

    if '':
        print(f"You typed: {user_input}")
```

```python {10}
print("Type something (or 'quit' to exit)")

while True:
    user_input = ''

    if False:
        print("Bye bye!")
        break

    if False:
        print(f"You typed: {user_input}")
```

```python {*}
print("Type something (or 'quit' to exit)")

while True:
    user_input = input("> ")

    if user_input.lower() == "quit":
        print("Bye bye!")
        break

    if user_input:
        print(f"You typed: {user_input}")
```

````
