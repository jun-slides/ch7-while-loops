---
layout: quote
---

# Exercise: Three Exits

Practice writing the same loop three different ways: the three patterns you've just learned.




Take the Pizza Toppings program and rewrite it three ways:


1. **Version 1**: use `while topping != 'quit':` (condition in the `while`)
2. **Version 2**: use an `active` flag and `while active:`
3. **Version 3**: use `while True:` with a `break` inside



All three should behave identically.



---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
prompt = "\nAdd a topping (or 'quit' to stop): "
```

```python {3-7}
prompt = "\nAdd a topping (or 'quit' to stop): "

# Version 1: condition in the while
topping = input(prompt)
while topping != 'quit':
    print(f"I am adding {topping} to your pizza.")
    topping = input(prompt)
```

```python {9-16}
prompt = "\nAdd a topping (or 'quit' to stop): "

# Version 1: condition in the while
topping = input(prompt)
while topping != 'quit':
    print(f"I am adding {topping} to your pizza.")
    topping = input(prompt)

# Version 2: active flag
active = True
while active:
    topping = input(prompt)
    if topping == 'quit':
        active = False
    else:
        print(f"I am adding {topping} to your pizza.")
```

```python {18-23}
prompt = "\nAdd a topping (or 'quit' to stop): "

# Version 1: condition in the while
topping = input(prompt)
while topping != 'quit':
    print(f"I am adding {topping} to your pizza.")
    topping = input(prompt)

# Version 2: active flag
active = True
while active:
    topping = input(prompt)
    if topping == 'quit':
        active = False
    else:
        print(f"I am adding {topping} to your pizza.")

# Version 3: while True with break
while True:
    topping = input(prompt)
    if topping == 'quit':
        break
    print(f"I am adding {topping} to your pizza.")
```

```python {*}
prompt = "\nAdd a topping (or 'quit' to stop): "

# Version 1: condition in the while
topping = input(prompt)
while topping != 'quit':
    print(f"I am adding {topping} to your pizza.")
    topping = input(prompt)

# Version 2: active flag
active = True
while active:
    topping = input(prompt)
    if topping == 'quit':
        active = False
    else:
        print(f"I am adding {topping} to your pizza.")

# Version 3: while True with break
while True:
    topping = input(prompt)
    if topping == 'quit':
        break
    print(f"I am adding {topping} to your pizza.")
```
````

