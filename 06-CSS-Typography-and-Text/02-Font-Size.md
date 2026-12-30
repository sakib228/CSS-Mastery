# ✍️ 02. CSS Font Size

> **Summary:** `font-size` sets text size using fixed (`px`) or relative (`rem`, `em`, `%`) units, while `clamp()` enables fluid responsive scaling within safe minimum and maximum limits.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Common Units](#4-common-units)
- [5. Code Example](#5-code-example)
- [6. Responsive Font Size](#6-responsive-font-size)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `font-size` property controls the size of text. CSS supports units such as `px`, `em`, `rem`, and percentage-based sizing.

## 2. সহজ বাংলা Explanation

- `font-size` দিয়ে text কত বড় বা ছোট হবে তা নির্ধারণ করা হয়।
- Responsive design-এর জন্য `rem`, `em`, এবং `clamp()` অনেক কাজে লাগে।

## 3. Syntax

```css
selector {
  font-size: value;
}
```

## 4. Common Units

```css
h1 {
  font-size: 32px;
}

p {
  font-size: 1rem;
}

small {
  font-size: 0.875rem;
}
```

- **`px`**: Fixed CSS pixel value.
- **`rem`**: Relative to the root element's (`<html>`) `font-size` (root element-এর `font-size` অনুযায়ী)।
- **`em`**: Relative to the parent element's `font-size` when used on `font-size` (সাধারণত current element-এর inherited বা parent `font-size`-এর ভিত্তিতে; `font-size`-এ ব্যবহৃত হলে parent-এর `font-size` অনুযায়ী হিসাব হয়)।

## 5. Code Example

### HTML
```html
<h1>CSS Typography</h1>
<p>Readable text matters.</p>
```

### CSS
```css
h1 {
  font-size: 2rem;
}

p {
  font-size: 1rem;
}
```

## 6. Responsive Font Size

```css
h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}
```

Font size will scale with viewport width but remain within the defined minimum (`2rem`) and maximum (`4rem`).

## 7. Real-Life Use Cases

- Heading hierarchy.
- Responsive text.
- Body readability.
- Button and navigation text.

## 8. Common Mistakes

- Making body text too small.
- Using only `px` without considering scalability.
- Using `vw` alone, which can make text excessively small or large.

## 9. Interview Questions

**Q1. What does `font-size` do?**  
It sets the size of text.

**Q2. What is `rem`?**  
A relative unit based on the root element's `font-size`.

**Q3. How can you make text responsive without many media queries?**  
Use `clamp()` with a flexible preferred value and fixed limits.

## 10. Practice Problems

1. Set paragraph font size to `18px`.
2. Create a heading using `2rem`.
3. Make a responsive heading using `clamp()`.
