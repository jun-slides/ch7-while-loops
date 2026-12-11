---
layout: quote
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

*Notice the loop condition is just `while active:`, very readable.*

</v-click>


---
layout: quote
---

# Why use a flag?


- `while active:` reads almost like plain English
- All the "should we stop?" logic lives inside the loop body
- Preferred in longer programs where multiple things might cause the loop to end


<v-click>

[QUESTION] How would you add a second quit word, say `'exit'`, alongside `'quit'`?

</v-click>
