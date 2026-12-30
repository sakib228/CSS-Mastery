# ✍️ 03. CSS Font Weight

> **Summary:** `font-weight` controls text thickness using keywords (`normal`, `bold`) or numeric values (`100`–`900`), depending on which weights the loaded font supports.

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

The `font-weight` property controls the thickness or boldness of text. Common values include:
- **`normal`** — usually `400`.
- **`bold`** — usually `700`.
- **`100` to `900`** — numeric weight values, when supported by the font.

## 2. সহজ বাংলা Explanation

- `font-weight` text কতটা মোটা বা bold হবে তা নির্ধারণ করে।
- Font-এর available weight অনুযায়ী browser সঠিক style দেখাবে।

## 3. Syntax

```css
selector {
  font-weight: value;
}
```

## 4. Code Example

### HTML
```html
<h1>Bold Heading</h1>
<p>Normal paragraph</p>
<strong>Important text</strong>
```

### CSS
```css
h1 {
  font-weight: 700;
}

p {
  font-weight: 400;
}

strong {
  font-weight: 900;
}
```

## 5. Expected Output

- Heading bold (`700`).
- Paragraph normal (`400`).
- `<strong>` text heavier (`900`) if the font supports that weight.

## 6. Real-Life Use Cases

- Heading emphasis.
- Buttons.
- Navigation links.
- Highlighting important content.

## 7. Common Mistakes

- Using a weight not supported by the loaded font.
- Assuming every font has all weights from `100` to `900`.
- Using bold everywhere, reducing visual hierarchy.

## 8. Interview Questions

**Q1. What is `font-weight`?**  
It controls the thickness of text.

**Q2. What is the typical numeric value of `normal`?**  
`400`.

**Q3. What is the typical numeric value of `bold`?**  
`700`.

## 9. Practice Problems

1. Create a bold heading.
2. Make a paragraph use weight `300` if the font supports it.
3. Use different weights to build a heading hierarchy.
