# 🎨 06. CSS Background Attachment

> **Summary:** `background-attachment` controls whether a background image scrolls with the element (`scroll`), stays locked to the viewport (`fixed`), or moves with an element's internal scroll content (`local`).

## 📚 Table of Contents
- [1. What is Background Attachment?](#1-what-is-background-attachment)
- [2. Syntax](#2-syntax)
- [3. Available Values](#3-available-values)
- [4. Scroll Example](#4-scroll-example)
- [5. Fixed Example](#5-fixed-example)
- [6. Local Example](#6-local-example)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What is Background Attachment?

The `background-attachment` property determines whether a background image scrolls with the page or remains fixed relative to the viewport.

## 2. Syntax

```css
selector {
    background-attachment: value;
}
```

## 3. Available Values

| Value | Description |
| :--- | :--- |
| `scroll` | Background scrolls with its element. |
| `fixed` | Background is fixed relative to the viewport. |
| `local` | Background scrolls with the element's scrollable content. |

## 4. Scroll Example

```css
.hero {
    background-image: url("hero.jpg");
    background-attachment: scroll;
}
```

## 5. Fixed Example

```css
.hero {
    min-height: 500px;
    background-image: url("hero.jpg");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}
```

## 6. Local Example

```css
.box {
    height: 200px;
    overflow: auto;
    background-image: url("pattern.jpg");
    background-attachment: local;
}
```

## 7. সহজ বাংলা Explanation

`background-attachment` ঠিক করে page scroll করলে background image কীভাবে আচরণ করবে।

- `scroll`: সাধারণভাবে element-এর সঙ্গে scroll করে।
- `fixed`: viewport-এর তুলনায় স্থির থাকে।
- `local`: element-এর নিজের scrollable content-এর সঙ্গে scroll করে।

## 8. Real-world Use Cases

- Parallax-style sections.
- Decorative scrolling areas.
- Long content containers.

## 9. Common Mistakes

- `fixed` এবং `local`-এর পার্থক্য না বোঝা।
- সব mobile browser-এ `fixed` background একইভাবে কাজ করবে ধরে নেওয়া।
- অতিরিক্ত `fixed` background ব্যবহার করে performance সমস্যা তৈরি করা।

## 10. Interview Questions

**Q1. What is `background-attachment`?**  
A CSS property that controls whether a background image is fixed to the viewport or scrolls with its element or scroll container.

**Q2. What is the difference between `fixed` and `scroll`?**  
`fixed` anchors the image relative to the viewport so it stays in place during page scrolling, whereas `scroll` moves the image along with the element.

**Q3. What does `local` do?**  
It anchors the background to the element's scrollable content so the image scrolls as you scroll inside that container.

## 11. Practice Problems

1. Create a section with a fixed background.
2. Create a normal scrolling background.
3. Experiment with `local` inside an overflow container.
