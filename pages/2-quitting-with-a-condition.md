---
layout: quote
---

# Quitting with a condition

Keep running the code until the user types `quit`

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/d6e340b265ce?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>

---
layout: quote
---

**Code**


````md magic-move {lines:true}
```python
message = input("Type something, Enter 'quit' to end the program: ")

```


```python
message = input("Type something, Enter 'quit' to end the program: ")

while message != 'quit':
```


```python
message = input("Type something, Enter 'quit' to end the program: ")

while message != 'quit':
    print(message)
    message = input("Type something, Enter 'quit' to end the program: ")
```
````

<v-click>

**How it works**

</v-click>

<v-clicks>

- `message != 'quit'` is checked before every iteration
- As long as it is `True`, the loop body runs
- The moment the user types `'quit'`, the condition becomes `False`. The loop exits naturally

</v-clicks>

