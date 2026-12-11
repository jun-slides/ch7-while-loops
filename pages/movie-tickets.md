---
layout: quote
---

# Exercise: Movie Tickets

Asks for ages in a loop and prints the right ticket price. Uses an `active` flag to control the loop.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/c00eedece906?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Ticket prices

- Under 3 years old: **free**
- 3–11 years old: **&#36;10**
- 12 or over: **&#36;15**



---
layout: quote
---

# Instructions

<v-clicks>

1. Set `active = True` and use `while active:`.
2. Ask for an age.
3. If number is typed, convert to `int` and print the right ticket price.
4. Otherwise, if `quit` is typed then set `active` to `False`

</v-clicks>





---
layout: quote
zoom: 1.1
---

# Solution

```python 
active = True

while active:
    age = input("Enter your age (or 'quit' to stop): ")
    if age.isdigit() and int(age) >= 0:
        age = int(age)
        if age < 3:
            print("Your entry is free")
        elif age < 12:
            print(f"Your price is $10")
        else:
            print(f"Your price is $15")

    elif age == 'quit':
        active = False
```


