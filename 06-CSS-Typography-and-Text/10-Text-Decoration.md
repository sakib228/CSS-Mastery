# ✍️ 10. CSS Text Decoration

> **Summary:** `text-decoration` adds or removes decorative lines (`underline`, `overline`, `line-through`, `none`) on text, and can be fine-tuned with color, style, and thickness.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Common Values](#4-common-values)
- [5. Advanced Decoration](#5-advanced-decoration)
- [6. Code Example](#6-code-example)
- [7. Expected Output](#7-expected-output)
- [8. Real-Life Use Cases](#8-real-life-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. English Explanation

The `text-decoration` property adds decorative lines to text, such as underlines, overlines, and line-through effects.

## 2. সহজ বাংলা Explanation

- `text-decoration` দিয়ে text-এর নিচে, উপরে বা মাঝখানে line তৈরি করা যায়।

## 3. Syntax

```css
selector {
  text-decoration: value;
}
```

## 4. Common Values

```css
.underline {
  text-decoration: underline;
}

.overline {
  text-decoration: overline;
}

.line-through {
  text-decoration: line-through;
}

.none {
  text-decoration: none;
}
```

## 5. Advanced Decoration

```css
a {
  text-decoration-line: underline;
  text-decoration-color: blue;
  text-decoration-style: dotted;
  text-decoration-thickness: 2px;
}
```

## 6. Code Example

### HTML
```html
<a href="#">Visit Website</a>
<p class="discount">৳1500</p>
```

### CSS
```css
a {
  text-decoration: underline;
}

.discount {
  text-decoration: line-through;
  color: gray;
}
```

## 7. Expected Output

- Link appears underlined.
- Discount text has a line through it.

## 8. Real-Life Use Cases

- Links.
- Discount prices.
- Editorial highlights.
- Decorative headings.

## 9. Common Mistakes

- Removing link underlines without adding another visual indication.
- Using `line-through` for ordinary content.
- Confusing `text-decoration` with `border-bottom`.

## 10. Interview Questions

**Q1. What is `text-decoration`?**  
It adds decorative lines to text.

**Q2. How can you remove an underline?**  
Use `text-decoration: none;`.

**Q3. What are common `text-decoration` values?**  
`underline`, `overline`, `line-through`, and `none`.

## 11. Practice Problems

1. Underline all links.
2. Create a `line-through` style for old prices.
3. Make a dotted underline with a custom color.
