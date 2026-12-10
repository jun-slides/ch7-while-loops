---
layout: quote
---

# Quitting with a condition

The most natural way to loop until the user is done is to put the quit condition right in the `while` statement:

```python
message = input("Type something, Enter 'quit' to end the program: ")

while message != 'quit':
    print(message)
    message = input("Type something, Enter 'quit' to end the program: ")
```


---
layout: quote
---

# How it works

<v-clicks>

- `message != 'quit'` is checked before every iteration
- As long as it is `True`, the loop body runs
- The moment the user types `'quit'`, the condition becomes `False`. The loop exits naturally

</v-clicks>

<v-click>

[QUESTION] What if you removed the `if message != 'quit':` check before printing — what would happen?

</v-click>


---
layout: quote
---

# Tracing the quit

Say the user types `hi`, then `quit`:

````md magic-move {lines:true}
```python {*|1}
message = input("Type something, Enter 'quit' to end the program: ")

while message != 'quit':
    print(message)
    message = input("Type something, Enter 'quit' to end the program: ")
```

```python {1|3}
message = 'hi'

while message != 'quit':
    print(message)
    message = input("Type something, Enter 'quit' to end the program: ")
```

```python {3}
message = 'hi'

while 'hi' != 'quit':
    print(message)
    message = input("Type something, Enter 'quit' to end the program: ")
```

```python {3|4}
message = 'hi'

while True:
    print(message)
    message = input("Type something, Enter 'quit' to end the program: ")
```

```python {4|5}
message = 'hi'

while True:
    print('hi')   # hi
    message = input("Type something, Enter 'quit' to end the program: ")
```

```python {5|3}
message = 'hi'

while True:
    print('hi')   # hi
    message = 'quit'
```

```python {3}
message = 'hi'

while 'quit' != 'quit':
    print('hi')   # hi
    message = 'quit'
```

```python {3}
message = 'hi'

while False:
    print('hi')   # hi
    message = 'quit'
```

```python {*}
message = input("Type something, Enter 'quit' to end the program: ")

while message != 'quit':
    print(message)
    message = input("Type something, Enter 'quit' to end the program: ")
```

````
