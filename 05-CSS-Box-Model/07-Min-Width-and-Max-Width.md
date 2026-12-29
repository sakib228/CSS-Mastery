# 📏 07. Min-Width and Max-Width

> **Summary:** `min-width` and `max-width` clamp an element's width between lower and upper bounds, making `width: 100%` or `90%` containers safe and readable across screen sizes.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Code Example](#4-code-example)
- [5. Expected Output](#5-expected-output)
- [6. Real-Life Use Cases](#6-real-life-use-cases)
- [7. Common Mistakes](#7-common-mistakes)
- [8. Interview Questions](#8-interview-questions)
- [9. Practice Problems](#9-practice-problems)

---

## 1. English Explanation

- **`min-width`** defines the smallest allowed width of an element.
- **`max-width`** defines the largest allowed width of an element.

These properties help control flexible and responsive layouts.

## 2. সহজ বাংলা Explanation

- **`min-width`** element কত ছোট হতে পারবে তার limit নির্ধারণ করে।
- **`max-width`** element কত বড় হতে পারবে তার limit নির্ধারণ করে।
- এগুলো responsive design-এ খুব কাজে লাগে।

## 3. Syntax

```css
.box {
  width: 100%;
  min-width: 250px;
  max-width: 800px;
}
```

## 4. Code Example

### HTML
```html
<div class="container">
  Responsive Container
</div>
```

### CSS
```css
.container {
  width: 90%;
  min-width: 250px;
  max-width: 800px;
  margin-inline: auto;
  background-color: lightblue;
}
```

## 5. Expected Output

- The container tries to use `90%` width.
- It won't become narrower than `250px`.
- It won't become wider than `800px`.
- `margin-inline: auto` centers it when there is extra available space.

> **Note:** If the viewport is narrower than `250px`, the minimum width may cause horizontal overflow.

## 6. Real-Life Use Cases

- Responsive website containers.
- Product cards.
- Sidebar layouts.
- Content sections with readable maximum width.

## 7. Common Mistakes

- Setting a large `min-width` that breaks mobile layouts.
- Expecting `max-width` alone to make an element responsive.
- Forgetting that `min-width` can override a smaller `width`.

## 8. Interview Questions

**Q1. What is `min-width`?**  
The minimum width an element is allowed to have.

**Q2. What is `max-width`?**  
The maximum width an element is allowed to have.

**Q3. Why use `max-width` with `width: 100%`?**  
To let a container shrink on smaller screens while limiting its maximum size.

## 9. Practice Problems

1. Create a container with `width: 90%`, `min-width: 280px`, and `max-width: 1000px`.
2. Make a responsive image that never exceeds its parent width.
3. Explain what happens if viewport width is less than `min-width`.
