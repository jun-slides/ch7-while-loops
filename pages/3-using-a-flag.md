---
layout: quote
zoom: 0.9
---

# Using a flag

For longer programs, it is cleaner to define a **flag**: a variable whose job is to signal whether the program should keep running:

```python
prompt = "Type something, Enter 'quit' to end the program: "

active = True
while active:
    message = input(prompt)
    if message == 'quit':
        active = False
    else:
        print(message)
```

<v-click>

[PREDICT] When does `active` become `False`? What happens to the loop then?

</v-click>

<v-click>

[TRY IT] Run it. Notice the loop condition is just `while active:`, very readable.

</v-click>


---
layout: quote
zoom: 0.9
---

# How the flag stops the loop

Say the user types `quit`:

````md magic-move {lines:true}
```python {*|4}
prompt = "Type something, Enter 'quit' to end the program: "

active = True
while active:
    message = input(prompt)
    if message == 'quit':
        active = False
    else:
        print(message)
```

```python {4|5}
prompt = "Type something, Enter 'quit' to end the program: "

active = True
while True:
    message = input(prompt)
    if message == 'quit':
        active = False
    else:
        print(message)
```

```python {5|6}
prompt = "Type something, Enter 'quit' to end the program: "

active = True
while True:
    message = 'quit'
    if message == 'quit':
        active = False
    else:
        print(message)
```

```python {6}
prompt = "Type something, Enter 'quit' to end the program: "

active = True
while True:
    message = 'quit'
    if 'quit' == 'quit':
        active = False
    else:
        print(message)
```

```python {6|7}
prompt = "Type something, Enter 'quit' to end the program: "

active = True
while True:
    message = 'quit'
    if True:
        active = False
    else:
        print(message)
```

```python {7|4}
prompt = "Type something, Enter 'quit' to end the program: "

active = True
while True:
    message = 'quit'
    if True:
        active = False   # flag is now False
    else:
        print(message)
```

```python {4}
prompt = "Type something, Enter 'quit' to end the program: "

active = True
while False:
    message = 'quit'
    if True:
        active = False   # flag is now False
    else:
        print(message)
```

```python {*}
prompt = "Type something, Enter 'quit' to end the program: "

active = True
while active:
    message = input(prompt)
    if message == 'quit':
        active = False
    else:
        print(message)
```

````


---
layout: quote
---

# Why use a flag?

<v-clicks>

- `while active:` reads almost like plain English
- All the "should we stop?" logic lives inside the loop body
- Preferred in longer programs where multiple things might cause the loop to end

</v-clicks>

<v-click>

[QUESTION] How would you add a second quit word, say `'exit'`, alongside `'quit'`?

</v-click>
