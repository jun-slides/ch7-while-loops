---
layout: quote
---

# Exercise: Pizza Toppings

Keeps asking for pizza toppings and prints a confirmation for each one. Stops cleanly when the user types 'quit', using a condition in the `while` statement, not a `break`.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/3a013cda6f70?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-clicks>

1. Ask for a topping in a `while` loop. Put the quit check in the condition, not inside the loop.
2. As long as the input is not `'quit'`, print `"I am adding [topping] to your pizza."`
3. Ask for the next topping at the end of the loop body.

</v-clicks>


---
layout: quote
---

# Expected output

```text
Add a topping (or 'quit' to stop): pepperoni
I am adding pepperoni to your pizza.
Add a topping (or 'quit' to stop): mushrooms
I am adding mushrooms to your pizza.
Add a topping (or 'quit' to stop): quit
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
prompt = "Add a topping (or 'quit' to stop): "
```

```python {3-6}
prompt = "Add a topping (or 'quit' to stop): "

topping = input(prompt)
while topping != 'quit':
    print(f"I am adding {topping} to your pizza.")
    topping = input(prompt)
```

```python {*}
prompt = "Add a topping (or 'quit' to stop): "

topping = input(prompt)
while topping != 'quit':
    print(f"I am adding {topping} to your pizza.")
    topping = input(prompt)
```
````


---
layout: quote
---

# Your turn

[TRY IT] Add a few toppings then type 'quit'.

<v-click>

[QUESTION] Why do we call `input(prompt)` twice, once before the loop and once at the end of the loop body?

</v-click>
