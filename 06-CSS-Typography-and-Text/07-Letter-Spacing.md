# ✍️ 07. CSS Letter Spacing

> **Summary:** `letter-spacing` adjusts horizontal tracking between characters—positive values spread letters out (common in uppercase labels), while negative values tighten large display headings.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Code Example](#4-code-example)
- [5. Expected Output](#5-expected-output)
- [6. Negative Letter Spacing](#6-negative-letter-spacing)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `letter-spacing` property controls the spacing between characters in text. It can be positive or negative.

## 2. সহজ বাংলা Explanation

- `letter-spacing` দিয়ে একটি letter থেকে পরের letter-এর দূরত্ব নিয়ন্ত্রণ করা হয়।
- Positive value দিলে letter দূরে যায়, negative value দিলে কাছাকাছি আসে।

## 3. Syntax

```css
selector {
  letter-spacing: value;
}
```

## 4. Code Example

### HTML
```html
<h1 class="heading">CSS MASTERY</h1>
<p class="normal">Normal letter spacing</p>
```

### CSS
```css
.heading {
  letter-spacing: 3px;
}

.normal {
  letter-spacing: normal;
}
```

## 5. Expected Output

The heading's characters will appear more spread out.

## 6. Negative Letter Spacing

```css
h1 {
  letter-spacing: -1px;
}
```

This can make large headings appear more compact.

## 7. Real-Life Use Cases

- Uppercase headings.
- Branding.
- Navigation labels.
- Compact display typography.

## 8. Common Mistakes

- Using too much positive spacing.
- Making body text difficult to read with negative spacing.
- Forgetting spacing is measured between characters, not words.

## 9. Interview Questions

**Q1. What is `letter-spacing`?**  
A CSS property that controls the space between characters.

**Q2. Can `letter-spacing` be negative?**  
Yes.

## 10. Practice Problems

1. Add `2px` `letter-spacing` to a heading.
2. Create a compact heading using negative spacing.
3. Compare `normal` and `5px` `letter-spacing`.
