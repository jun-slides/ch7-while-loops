---
layout: quote
---

# Quick Reference: Concepts (1/2)

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Basic while loop</td><td><code>while count &lt;= 10:</code></td></tr>
    <tr v-click><td>Quit with a condition</td><td><code>while message != 'quit':</code></td></tr>
    <tr v-click><td>Flag pattern</td><td><code>active = True</code> then <code>while active:</code></td></tr>
    <tr v-click><td>Loop forever</td><td><code>while True:</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Quick Reference: Concepts (2/2)

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Exit loop</td><td><code>break</code></td></tr>
    <tr v-click><td>Skip to next iteration</td><td><code>continue</code></td></tr>
    <tr v-click><td>Increment shorthand</td><td><code>count += 1</code></td></tr>
    <tr v-click><td>Input validation pattern</td><td><code>while True: ... if valid: break</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Quick Reference: for vs while

<table>
  <thead>
    <tr><th>Use for</th><th>Use while</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Known number of repetitions</td><td>Unknown number of repetitions</td></tr>
    <tr v-click><td>Iterating through a list or range</td><td>Waiting for a condition to change</td></tr>
    <tr v-click><td><code>for item in items:</code></td><td><code>while condition:</code></td></tr>
    <tr v-click><td><code>for i in range(n):</code></td><td><code>while True: ... break</code></td></tr>
  </tbody>
</table>


---
layout: quote
zoom: 0.9
---

# Quick Reference: Common input validation patterns

<table>
  <thead>
    <tr><th>Validate</th><th>Key check</th><th>Pattern</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Number in a range</td><td><code>.isdigit()</code> then range check</td><td><code>if not entry.isdigit(): continue</code> → <code>if n &lt; 1 or n &gt; 10: continue</code></td></tr>
    <tr v-click><td>Non-empty string</td><td>Truthy check on string</td><td><code>if not user_input: continue</code></td></tr>
    <tr v-click><td>Option from a list</td><td><code>in</code> operator</td><td><code>if choice in options: break</code></td></tr>
  </tbody>
</table>
