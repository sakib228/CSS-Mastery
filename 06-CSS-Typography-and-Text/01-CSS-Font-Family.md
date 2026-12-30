# ✍️ 01. CSS Font Family

> **Summary:** `font-family` defines a prioritized font stack with fallback and generic families so text renders reliably even when a preferred font is unavailable.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Generic Font Families](#4-generic-font-families)
- [5. Code Example](#5-code-example)
- [6. Expected Output](#6-expected-output)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `font-family` property specifies which font should be used to display text. You can provide multiple fonts as a fallback list. If the first font is unavailable, the browser tries the next one.

## 2. সহজ বাংলা Explanation

- `font-family` দিয়ে ঠিক করা হয় website-এর text কোন font-এ দেখাবে।
- একাধিক font দেওয়া যায়। প্রথম font না থাকলে browser পরের font ব্যবহার করবে।

## 3. Syntax

```css
selector {
  font-family: "Font Name", fallback-font, generic-family;
}
```

## 4. Generic Font Families

| Family | Description |
| :--- | :--- |
| `serif` | Decorative strokes, traditional look. |
| `sans-serif` | Clean and modern look. |
| `monospace` | Characters usually have equal width. |
| `cursive` | Handwriting-like style. |
| `fantasy` | Decorative display style. |

## 5. Code Example

### HTML
```html
<h1>Welcome to CSS Mastery</h1>
<p>Learn CSS typography.</p>
```

### CSS
```css
body {
  font-family: Arial, Helvetica, sans-serif;
}

h1 {
  font-family: Georgia, "Times New Roman", serif;
}
```

## 6. Expected Output

- Body text uses `Arial` when available.
- Heading uses `Georgia` when available.
- Fallback fonts are used if the preferred font is missing.

## 7. Real-Life Use Cases

- Choosing a readable website font.
- Creating different heading and body typography.
- Maintaining consistent branding.
- Providing fallback fonts.

## 8. Common Mistakes

- Forgetting quotation marks around font names containing spaces.
- Providing no fallback font.
- Using too many different fonts in one design.

## 9. Interview Questions

**Q1. What is `font-family`?**  
A CSS property that specifies the font used to render text.

**Q2. Why use fallback fonts?**  
To ensure readable text when the preferred font is unavailable.

**Q3. What is a generic font family?**  
A broad font category such as `serif` or `sans-serif`.

## 10. Practice Problems

1. Set the body font to `Arial` with a `sans-serif` fallback.
2. Set headings to `Georgia`.
3. Create a `monospace` style for code text.
