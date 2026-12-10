---
layout: quote
---

# The while loop

A **while** loop repeats code **as long as a condition is True**:

```python {*|3|4|5|3}
count = 1

while count <= 5:
    print(count)
    count += 1
```


---
layout: quote
---

# How a while loop works

<v-clicks>

1. Check the condition: `count <= 5`. Is it True?
2. If True: run the indented code
3. Go back to the top and check again
4. If False: stop looping

</v-clicks>

<v-click>

Something inside the loop must eventually make the condition False! If nothing changes, the loop runs forever. This is called an **infinite loop**.

</v-click>


---
layout: quote
---

# Tracing the first check

The first time through, `count` is `1`:

````md magic-move {lines:true}
```python {*|3}
count = 1

while count <= 5:
    print(count)
    count += 1
```

```python {3}
count = 1

while 1 <= 5:
    print(count)
    count += 1
```

```python {3|4}
count = 1

while True:
    print(count)
    count += 1
```

```python {4|5}
count = 1

while True:
    print(count)   # 1
    count += 1
```

```python {5}
count = 1

while True:
    print(count)   # 1
    count += 1   # count is now 2
```

```python {*}
count = 1

while count <= 5:
    print(count)
    count += 1
```

````


---
layout: quote
---

# For vs while

```python {*|1-3|5-9}
# FOR loop — when you know how many times
for i in range(5):
    print(i)

# WHILE loop — same output, different approach
i = 0
while i < 5:
    print(i)
    i += 1
```


---
layout: quote
---

# Rule of thumb

<v-clicks>

- Use `for` when iterating through a list or a known range
- Use `while` when you don't know how many times (wait until a condition changes)

</v-clicks>
