---
layout: quote
---

# Exercise: Countdown

Counts down from a number the user provides, then prints "Blast off!".

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/94e7d501819e?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-clicks>

1. Ask for the number to count down from.
2. count down using a while loop
3. finally print Blast off!

</v-clicks>


---
layout: quote
---

# Expected output

```text
Count down from: 5
5
4
3
2
1
Blast off!
```


---
layout: quote
---

# Starting code

```python
# Step 1: Ask for a starting number
start = int(input("Count down from: "))

# Step 2: Use a while loop to count down
# Print each number and decrease by 1

# Step 3: Print "Blast off!" after the loop
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
start = int(input("Count down from: "))
```

```python {3-5}
start = int(input("Count down from: "))

while start > 0:
    print(start)
    start -= 1
```

```python {7}
start = int(input("Count down from: "))

while start > 0:
    print(start)
    start -= 1

print("Blast off!")
```

```python {*}
start = int(input("Count down from: "))

while start > 0:
    print(start)
    start -= 1

print("Blast off!")
```
````


---
layout: quote
---

# How the countdown works

Say the user types `1`:

````md magic-move {lines:true}
```python {*|1}
start = int(input("Count down from: "))

while start > 0:
    print(start)
    start -= 1

print("Blast off!")
```

```python {1}
start = int('1')

while start > 0:
    print(start)
    start -= 1

print("Blast off!")
```

```python {1|3}
start = 1

while start > 0:
    print(start)
    start -= 1

print("Blast off!")
```

```python {3}
start = 1

while 1 > 0:
    print(start)
    start -= 1

print("Blast off!")
```

```python {3|4}
start = 1

while True:
    print(start)
    start -= 1

print("Blast off!")
```

```python {4|5}
start = 1

while True:
    print(1)   # 1
    start -= 1

print("Blast off!")
```

```python {5}
start = 1

while True:
    print(1)   # 1
    start = 1 - 1

print("Blast off!")
```

```python {5|3}
start = 1

while True:
    print(1)   # 1
    start = 0

print("Blast off!")
```

```python {3}
start = 1

while 0 > 0:
    print(1)   # 1
    start = 0

print("Blast off!")
```

```python {3|7}
start = 1

while False:
    print(1)   # 1
    start = 0

print("Blast off!")
```

```python {7}
start = 1

while False:
    print(1)   # 1
    start = 0

print("Blast off!")   # Blast off!
```

```python {*}
start = int(input("Count down from: "))

while start > 0:
    print(start)
    start -= 1

print("Blast off!")
```

````


---
layout: quote
---

# Your turn

[TRY IT] Count down from 5 and 10.
