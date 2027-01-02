# 🧹 09. CSS Clear Property

> **Summary:** `clear` pushes an element below preceding `left`, `right`, or `both` floats so it cannot sit beside them—while `display: flow-root` (or a clearfix) makes a parent container encompass floated children.

## 📚 Table of Contents
- [1. What Is Clear?](#1-what-is-clear)
- [2. Clear Values](#2-clear-values)
- [3. Clear Left](#3-clear-left)
- [4. Clear Right](#4-clear-right)
- [5. Clear Both](#5-clear-both)
- [6. Clear and Float Relationship](#6-clear-and-float-relationship)
- [7. Clearfix Technique](#7-clearfix-technique)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Is Clear?

**English Explanation:**  
The CSS `clear` property controls whether an element can be positioned alongside floated elements.

**সহজ বাংলা Explanation:**  
কোনো element-এর পাশে floated element থাকলে `clear` ব্যবহার করে সেই float-এর পাশে না থেকে নিচে চলে যেতে বলা যায়।

## 2. Clear Values

| Value | Meaning |
| :--- | :--- |
| `none` | Default behavior. |
| `left` | Clear left floats. |
| `right` | Clear right floats. |
| `both` | Clear both left and right floats. |
| `inline-start` | Clear floats on the inline-start side. |
| `inline-end` | Clear floats on the inline-end side. |

## 3. Clear Left

```css
.footer {
  clear: left;
}
```

The element will be positioned below preceding left floats when necessary.

## 4. Clear Right

```css
.footer {
  clear: right;
}
```

The element will be positioned below preceding right floats when necessary.

## 5. Clear Both

```css
.footer {
  clear: both;
}
```

This clears both left and right floats.

## 6. Clear and Float Relationship

```html
<div class="float-box">Floated Box</div>

<p class="normal-text">
  This text can wrap around the floated box.
</p>

<div class="clear-box">
  This element clears the float.
</div>
```

```css
.float-box {
  width: 150px;
  height: 100px;
  float: left;
  background-color: lightblue;
  margin-right: 15px;
}

.clear-box {
  clear: both;
  background-color: lightgreen;
  padding: 15px;
}
```

**Expected Output:**  
The clear box will not sit alongside the preceding left float.

## 7. Clearfix Technique

Sometimes a parent container may not naturally contain its floated children in the way developers expect. A common clearfix technique is:

```css
.container::after {
  content: "";
  display: table;
  clear: both;
}
```

**Example:**

```html
<div class="container">
  <div class="float-box">Left</div>
  <div class="float-box">Right</div>
</div>
```

```css
.container {
  border: 2px solid black;
}

.float-box {
  float: left;
  width: 100px;
  height: 100px;
  background-color: skyblue;
  margin: 10px;
}

.container::after {
  content: "";
  display: table;
  clear: both;
}
```

The clearfix makes the container account for the floated children in its layout. Modern alternatives include using `display: flow-root` on the parent:

```css
.container {
  display: flow-root;
}
```

## 8. Common Mistakes

- Confusing `clear` with `float`.
- Applying `clear` to the floated element itself without understanding the effect.
- Forgetting to clear content below floats.
- Using old clearfix hacks unnecessarily.
- Assuming `clear` is required for Flexbox or Grid.

## 9. Interview Questions

**Q1. What is the `clear` property?**  
A CSS property that specifies whether an element must move below preceding floated boxes on its left, right, or both sides.

**Q2. Why do we use `clear`?**  
To stop footers, headings, or sections from wrapping beside floated images or columns.

**Q3. What is the difference between `clear: left` and `clear: right`?**  
`clear: left` drops the element below preceding left-floated boxes only, while `clear: right` drops it below preceding right-floated boxes only.

**Q4. What does `clear: both` do?**  
It ensures the element sits below all preceding left and right floats.

**Q5. What is clearfix?**  
A CSS pattern—traditionally a `::after` pseudo-element with `clear: both`—that forces a parent container to enclose floated children.

**Q6. What is `display: flow-root`?**  
A display value that establishes a new block formatting context on a container so it contains floats and prevents margin collapse without extra pseudo-elements.

**Q7. Is `clear` required for Flexbox?**  
No—flex containers naturally size around their flex items, so float-clearing rules do not apply to flex layouts.

## 10. Practice Problems

1. Create a floated image.
2. Add a paragraph beside it.
3. Create a footer below the float.
4. Apply `clear: both`.
5. Create a container with floated children.
6. Compare clearfix with `display: flow-root`.

## Quick Revision

- `clear` controls placement alongside floats.
- `clear: left` clears left floats.
- `clear: right` clears right floats.
- `clear: both` clears both sides.
- `display: flow-root` is a modern way to establish a block formatting context that contains floats.
