# ✍️ 17. Web Fonts

> **Summary:** Web fonts load custom typefaces onto a webpage via `@font-face`, with `WOFF2` preferred for compression and `font-display: swap` preventing invisible text while fonts download.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Folder Structure](#4-folder-structure)
- [5. Code Example](#5-code-example)
- [6. Expected Output](#6-expected-output)
- [7. Font Formats](#7-font-formats)
- [8. Real-Life Use Cases](#8-real-life-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. English Explanation

Web fonts allow websites to use fonts that may not be installed on a visitor's device. A font file can be hosted on your own server and loaded using the `@font-face` CSS rule.

## 2. সহজ বাংলা Explanation

- Visitor-এর computer-এ font install না থাকলেও website-এ custom font দেখানোর জন্য web font ব্যবহার করা হয়।
- Font file project-এর মধ্যে রেখে `@font-face` দিয়ে CSS-এ load করা যায়।

## 3. Syntax

```css
@font-face {
  font-family: "MyFont";
  src: url("fonts/my-font.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
}
```

## 4. Folder Structure

```text
project/
│
├── index.html
├── css/
│   └── style.css
└── fonts/
    └── my-font.woff2
```

## 5. Code Example

```css
@font-face {
  font-family: "MyFont";
  src: url("../fonts/my-font.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "MyFont", Arial, sans-serif;
}
```

## 6. Expected Output

The browser loads the custom font and displays text in that typeface when loading succeeds. `font-display: swap` allows fallback text to appear while the custom font loads.

## 7. Font Formats

- `woff`
- `woff2`
- `ttf`
- `otf`

`WOFF2` is commonly preferred for modern web use because it provides efficient compression.

## 8. Real-Life Use Cases

- Brand typography.
- Custom website design.
- Offline or self-hosted font assets.
- Consistent font rendering.

## 9. Common Mistakes

- Using an incorrect font path.
- Forgetting to declare the correct weight and style.
- Loading unnecessary font files and weights.
- Ignoring `font-display` behavior.

## 10. Interview Questions

**Q1. What is a web font?**  
A font loaded by a website instead of relying only on installed system fonts.

**Q2. What is `@font-face`?**  
A CSS rule that defines a font resource for use on a webpage.

**Q3. Why use `WOFF2`?**  
It is optimized for web delivery and generally offers efficient compression.

## 11. Practice Problems

1. Load a custom font from a local `fonts` folder.
2. Define a separate `700` weight `@font-face`.
3. Use `font-display: swap` with a fallback font.
