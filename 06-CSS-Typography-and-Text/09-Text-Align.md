# ✍️ 09. CSS Text Align

> **Summary:** `text-align` controls the horizontal alignment of inline content inside a block container (`left`, `center`, `right`, `justify`, plus logical values `start` and `end`), not the positioning of the block element itself.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Common Values](#4-common-values)
- [5. Code Example](#5-code-example)
- [6. Expected Output](#6-expected-output)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `text-align` property controls the horizontal alignment of inline content inside a block container.

## 2. সহজ বাংলা Explanation

- `text-align` দিয়ে কোনো container-এর ভেতরে text বা inline content বাম, ডান, মাঝখানে অথবা দুই পাশে aligned করা যায়।

## 3. Syntax

```css
selector {
  text-align: value;
}
```

## 4. Common Values

```css
.left {
  text-align: left;
}

.center {
  text-align: center;
}

.right {
  text-align: right;
}

.justify {
  text-align: justify;
}
```

`start` and `end` are also useful logical alignment values.

## 5. Code Example

### HTML
```html
<div class="card">
  <h2>Welcome</h2>
  <p>Learn CSS step by step.</p>
</div>
```

### CSS
```css
.card {
  text-align: center;
}
```

## 6. Expected Output

The heading and paragraph text will be horizontally centered inside the card.

## 7. Real-Life Use Cases

- Hero section text.
- Card headings.
- Article content.
- Footer text.

## 8. Common Mistakes

- Thinking `text-align` centers the block element itself.
- Using `justify` for short paragraphs.
- Applying `text-align` to an element without understanding its content layout.

## 9. Interview Questions

**Q1. What does `text-align` do?**  
It aligns inline content horizontally inside a block container.

**Q2. Does `text-align` center a `div` itself?**  
No. It aligns the `div`'s inline content, not the `div`'s own position.

**Q3. What is `text-align: justify`?**  
It adjusts spacing so lines align with both sides of the text container, except typically the final line.

## 10. Practice Problems

1. Center a card's text.
2. Align a heading to the right.
3. Create a paragraph with justified alignment.
