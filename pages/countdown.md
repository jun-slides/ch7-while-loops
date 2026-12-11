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

<v-click>

1. Ask for the number to count down from.
2. count down using a while loop
3. finally print Blast off!

</v-click>

<br>

<v-click>

**Expected output**

```text
Count down from: 5
5
4
3
2
1
Blast off!
```

</v-click>

---
layout: quote
---

# Exercise: Countdown


**Starting code**

```python {lines:true}
# Step 1: Ask for a starting number
start = int(input("Count down from: "))

# Step 2: Use a while loop to count down
# Print each number and decrease by 1

# Step 3: Print "Blast off!" after the loop
```

<v-click>

**Solution**


```python {lines:true}
start = int(input("Count down from: "))

while start > 0:
    print(start)
    start -= 1

print("Blast off!")
```

</v-click>


<v-click>

[QUESTION] how do make it so that it prints one number every second?

</v-click>
