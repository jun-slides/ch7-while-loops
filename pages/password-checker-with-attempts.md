---
layout: quote
---

# Exercise: Password Checker with Attempts

Gives the user 3 attempts to enter the correct password. Uses a while loop to count attempts and `break` to exit early on success.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/e6d7fb754339?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.9
---

# Instructions

<v-clicks>

1. Set a secret password and a maximum number of attempts (3).
2. Use a `while` loop: keep looping while the attempt count hasn't run out.
3. Show which attempt the user is on (e.g. `"Attempt 1/3"`).
4. If the password is correct: print success and `break`.
5. If wrong: increment the counter and print a failure message.
6. After the loop, if they never got it right, print a lock-out message.

</v-clicks>


---
layout: quote
---

# Expected output 1

Correct guess on attempt 2:

```text
Attempt 1/3 - Enter password: hello
Wrong password.
Attempt 2/3 - Enter password: python123
Access granted! ✅
```


---
layout: quote
---

# Expected output 2

Locked out:

```text
Attempt 1/3 - Enter password: abc
Wrong password.
Attempt 2/3 - Enter password: xyz
Wrong password.
Attempt 3/3 - Enter password: nope
Wrong password.
Too many failed attempts. Locked out! 🔒
```


---
layout: quote
---

# Starting code

```python
secret_password = "python123"
max_attempts = 3
attempt = 1
logged_in = False

print(f"The correct password is: {secret_password}\n")

# While attempt <= max_attempts:
#   Show "Attempt X/max_attempts - Enter password: "
#   If correct: set logged_in = True and break
#   If wrong: print failure and increment attempt

# After the loop: if not logged_in, print lock-out message
```


---
layout: quote
zoom: 0.9
---

# Solution

````md magic-move {lines:true}
```python {*}
secret_password = "python123"
max_attempts = 3
attempt = 1
logged_in = False
```

```python {6}
secret_password = "python123"
max_attempts = 3
attempt = 1
logged_in = False

print(f"The correct password is: {secret_password}\n")
```

```python {8-16}
secret_password = "python123"
max_attempts = 3
attempt = 1
logged_in = False

print(f"The correct password is: {secret_password}\n")

while attempt <= max_attempts:
    password = input(f"Attempt {attempt}/{max_attempts} - Enter password: ")
    if password == secret_password:
        print("Access granted! ✅")
        logged_in = True
        break
    else:
        print("Wrong password.")
        attempt += 1
```

```python {18-19}
secret_password = "python123"
max_attempts = 3
attempt = 1
logged_in = False

print(f"The correct password is: {secret_password}\n")

while attempt <= max_attempts:
    password = input(f"Attempt {attempt}/{max_attempts} - Enter password: ")
    if password == secret_password:
        print("Access granted! ✅")
        logged_in = True
        break
    else:
        print("Wrong password.")
        attempt += 1

if not logged_in:
    print("Too many failed attempts. Locked out! 🔒")
```

```python {*}
secret_password = "python123"
max_attempts = 3
attempt = 1
logged_in = False

print(f"The correct password is: {secret_password}\n")

while attempt <= max_attempts:
    password = input(f"Attempt {attempt}/{max_attempts} - Enter password: ")
    if password == secret_password:
        print("Access granted! ✅")
        logged_in = True
        break
    else:
        print("Wrong password.")
        attempt += 1

if not logged_in:
    print("Too many failed attempts. Locked out! 🔒")
```
````


---
layout: quote
---

# Your turn

[TRY IT] Try to guess the password (it's right there in the code!).

<v-click>

[QUESTION] Why is `while attempt <= max_attempts` a better fit here than `for attempt in range(max_attempts)`?

</v-click>
