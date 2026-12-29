# 📦 14. CSS Box Model Practice

**CSS Mastery — Phase 04**

> **Summary:** Practical exercises covering Box Model concepts, `content-box` and `border-box` calculations, layout coding tasks, and real-world overflow/card challenges.

## 📚 Table of Contents
- [🧠 Section 01 — Conceptual Questions](#section-01--conceptual-questions)
- [🧮 Section 02 — Calculation Problems](#section-02--calculation-problems)
- [💻 Section 03 — Coding Problems](#section-03--coding-problems)
- [🌍 Section 04 — Real-World Challenge](#section-04--real-world-challenge)
- [🎯 Final Revision Checklist](#final-revision-checklist)

---

> **Note:** এই file-এ Box Model-এর calculation, padding, border, margin, box-sizing, overflow এবং real-world layout নিয়ে practice থাকবে। Try solving each problem before expanding its solution.

## 🧠 Section 01 — Conceptual Questions

### Q1. What are the four parts of the CSS Box Model?
<details>
<summary>Show Answer</summary>

Content, Padding, Border, and Margin.
</details>

### Q2. What is the difference between padding and margin?
<details>
<summary>Show Answer</summary>

Padding content-এর ভেতরের spacing তৈরি করে। Margin element-এর border-এর বাইরের spacing তৈরি করে।
</details>

### Q3. What is the default box-sizing value?
<details>
<summary>Show Answer</summary>

`content-box`
</details>

### Q4. What is the difference between content-box and border-box?
<details>
<summary>Show Answer</summary>

`content-box` width/height শুধু content-এর size নির্ধারণ করে। `border-box` width/height-এর মধ্যে content, padding এবং border অন্তর্ভুক্ত থাকে।
</details>

### Q5. What is margin collapse?
<details>
<summary>Show Answer</summary>

কিছু vertical margin একসঙ্গে মিলিত হয়ে একটি margin হিসেবে কাজ করাকে margin collapse বলে।
</details>

---

## 🧮 Section 02 — Calculation Problems

### Q6. Calculate Total Width

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

<details>
<summary>Show Solution</summary>

```text
Total Width = 200 + 40 + 10
            = 250px
```
</details>

### Q7. Calculate Total Height

```css
.box {
  height: 100px;
  padding: 15px;
  border: 3px solid black;
}
```

<details>
<summary>Show Solution</summary>

```text
Total Height = 100 + 30 + 6
             = 136px
```
</details>

### Q8. Border-Box Content Width

```css
.box {
  width: 400px;
  padding: 30px;
  border: 5px solid black;
  box-sizing: border-box;
}
```

<details>
<summary>Show Solution</summary>

```text
Content Width = 400 - 60 - 10
              = 330px
```
</details>

### Q9. Include Margin

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
}
```

<details>
<summary>Show Solution</summary>

```text
Element Width = 300 + 40 + 10 = 350px
Space Including Margin = 350 + 20 = 370px
```
</details>

---

## 💻 Section 03 — Coding Problems

### Q10. Create a Card
Create a card with:
- Width: `300px`
- Padding: `20px`
- Border: `2px solid navy`
- Margin: `25px`
- Background: `lightblue`

<details>
<summary>Show Solution</summary>

```html
<div class="card">
  <h2>CSS Card</h2>
  <p>Learning the Box Model.</p>
</div>
```

```css
.card {
  width: 300px;
  padding: 20px;
  border: 2px solid navy;
  margin: 25px;
  background-color: lightblue;
}
```
</details>

### Q11. Make a Responsive Container
Create a container that:
- Uses `90%` width
- Has maximum width `1000px`
- Is centered horizontally

<details>
<summary>Show Solution</summary>

```css
.container {
  width: 90%;
  max-width: 1000px;
  margin-inline: auto;
}
```
</details>

### Q12. Apply Global Border-Box

<details>
<summary>Show Solution</summary>

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```
</details>

### Q13. Create a Scrollable Box

<details>
<summary>Show Solution</summary>

```css
.content {
  width: 300px;
  height: 200px;
  padding: 15px;
  border: 2px solid black;
  overflow: auto;
}
```
</details>

### Q14. Add Focus Outline

<details>
<summary>Show Solution</summary>

```css
button:focus-visible {
  outline: 3px solid royalblue;
  outline-offset: 4px;
}
```
</details>

### Q15. Center a Fixed-Width Block

<details>
<summary>Show Solution</summary>

```css
.container {
  width: 600px;
  max-width: 100%;
  margin-inline: auto;
}
```
</details>

---

## 🌍 Section 04 — Real-World Challenge

### Q16. Build a Responsive Product Card
Requirements:
- Card width should fit its parent.
- Maximum width: `350px`.
- Padding: `20px`.
- Border: `1px solid #ddd`.
- Use `border-box`.
- Center the card.

<details>
<summary>Show Solution</summary>

```html
<div class="product-card">
  <h2>Wireless Headphone</h2>
  <p>Comfortable and stylish headphones.</p>
  <button>View Product</button>
</div>
```

```css
.product-card {
  box-sizing: border-box;
  width: 100%;
  max-width: 350px;
  padding: 20px;
  border: 1px solid #ddd;
  margin-inline: auto;
  border-radius: 8px;
}

.product-card button {
  padding: 10px 20px;
  border: none;
  background-color: navy;
  color: white;
}
```
</details>

### Q17. Fix a Box Overflow Problem
Problem:
```css
.box {
  width: 100%;
  padding: 20px;
  border: 5px solid black;
}
```
This may exceed its parent's width with `content-box`.

<details>
<summary>Show Solution</summary>

```css
.box {
  width: 100%;
  padding: 20px;
  border: 5px solid black;
  box-sizing: border-box;
}
```
</details>

---

## 🎯 Final Revision Checklist

- [ ] I understand the four Box Model layers.
- [ ] I can explain `padding` vs `margin`.
- [ ] I can calculate `content-box` width and height.
- [ ] I understand `border-box`.
- [ ] I can use `min-width` and `max-width`.
- [ ] I understand margin collapse.
- [ ] I can control `overflow`.
- [ ] I understand `border` vs `outline`.
- [ ] I can build responsive cards using Box Model concepts.

> Practice these problems without looking at the solutions first.
