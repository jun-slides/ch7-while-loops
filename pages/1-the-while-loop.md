---
layout: quote
---

# The while loop

A **while** loop repeats code **as long as a condition is True**:

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

<v-click>

**How a while loop works**

</v-click>

<v-clicks>


1. Check the condition: `count <= 5`. Is it True?
2. If True: run the indented code
3. Go back to the top and check again
4. If False: stop looping

</v-clicks>

<v-click>

*Something inside the loop must eventually make the condition False! If nothing changes, the loop runs forever. This is called an **infinite loop**.*

</v-click>


---
layout: quote
zoom: 1.2
---

# Tracing the while loop

Follow `count` as the loop runs until the condition becomes `False`:

````md magic-move {lines:true, duration:450}
```python {*|1}
count = 1

while count <= 5:
    print(count)
    count += 1
```

```python {1|3}
count = 1     # count: 1

while count <= 5:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 1

while 1 <= 5:
    print(count)
    count += 1
```

```python {3|4}
count = 1     # count: 1

while True:
    print(count)
    count += 1
```

```python {4}
count = 1     # count: 1

while True:
    print(1)
    count += 1
```

```python {4}
count = 1     # count: 1

while True:
    print(1)   # 1
    count += 1
```

```python {4|5}
count = 1     # count: 1

while True:
    print(count)
    count += 1
```

```python {5}
count = 1     # count: 1

while True:
    print(count)
    count = 1 + 1
```

```python {5}
count = 1     # count: 1

while True:
    print(count)
    count = 2
```

```python {1,5}
count = 1     # count: 2

while True:
    print(count)
    count = 2
```

```python {5|3}
count = 1     # count: 2

while True:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 2

while count <= 5:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 2

while 2 <= 5:
    print(count)
    count += 1
```

```python {3|4}
count = 1     # count: 2

while True:
    print(count)
    count += 1
```

```python {4}
count = 1     # count: 2

while True:
    print(2)
    count += 1
```

```python {4}
count = 1     # count: 2

while True:
    print(2)   # 2
    count += 1
```

```python {4|5}
count = 1     # count: 2

while True:
    print(count)
    count += 1
```

```python {5}
count = 1     # count: 2

while True:
    print(count)
    count = 2 + 1
```

```python {5}
count = 1     # count: 2

while True:
    print(count)
    count = 3
```

```python {1,5}
count = 1     # count: 3

while True:
    print(count)
    count = 3
```

```python {5|3}
count = 1     # count: 3

while True:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 3

while count <= 5:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 3

while 3 <= 5:
    print(count)
    count += 1
```

```python {3|4}
count = 1     # count: 3

while True:
    print(count)
    count += 1
```

```python {4}
count = 1     # count: 3

while True:
    print(3)
    count += 1
```

```python {4}
count = 1     # count: 3

while True:
    print(3)   # 3
    count += 1
```

```python {4|5}
count = 1     # count: 3

while True:
    print(count)
    count += 1
```

```python {5}
count = 1     # count: 3

while True:
    print(count)
    count = 3 + 1
```

```python {5}
count = 1     # count: 3

while True:
    print(count)
    count = 4
```

```python {1,5}
count = 1     # count: 4

while True:
    print(count)
    count = 4
```

```python {5|3}
count = 1     # count: 4

while True:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 4

while count <= 5:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 4

while 4 <= 5:
    print(count)
    count += 1
```

```python {3|4}
count = 1     # count: 4

while True:
    print(count)
    count += 1
```

```python {4}
count = 1     # count: 4

while True:
    print(4)
    count += 1
```

```python {4}
count = 1     # count: 4

while True:
    print(4)   # 4
    count += 1
```

```python {4|5}
count = 1     # count: 4

while True:
    print(count)
    count += 1
```

```python {5}
count = 1     # count: 4

while True:
    print(count)
    count = 4 + 1
```

```python {5}
count = 1     # count: 4

while True:
    print(count)
    count = 5
```

```python {1,5}
count = 1     # count: 5

while True:
    print(count)
    count = 5
```

```python {5|3}
count = 1     # count: 5

while True:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 5

while count <= 5:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 5

while 5 <= 5:
    print(count)
    count += 1
```

```python {3|4}
count = 1     # count: 5

while True:
    print(count)
    count += 1
```

```python {4}
count = 1     # count: 5

while True:
    print(5)
    count += 1
```

```python {4}
count = 1     # count: 5

while True:
    print(5)   # 5
    count += 1
```

```python {4|5}
count = 1     # count: 5

while True:
    print(count)
    count += 1
```

```python {5}
count = 1     # count: 5

while True:
    print(count)
    count = 5 + 1
```

```python {5}
count = 1     # count: 5

while True:
    print(count)
    count = 6
```

```python {1,5}
count = 1     # count: 6

while True:
    print(count)
    count = 6
```

```python {5|3}
count = 1     # count: 6

while True:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 6

while count <= 5:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 6

while 6 <= 5:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 6

while False:
    print(count)
    count += 1
```

```python {3}
count = 1     # count: 6

while False:     # condition is False, loop ends
    print(count)
    count += 1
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
zoom: 1.2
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


