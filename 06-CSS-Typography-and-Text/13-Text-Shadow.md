# ✍️ 13. CSS Text Shadow

> **Summary:** `text-shadow` renders single or comma-separated shadows behind text using horizontal offset, vertical offset, optional blur radius, and color to improve contrast or add depth.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Code Example](#4-code-example)
- [5. Expected Output](#5-expected-output)
- [6. Multiple Shadows](#6-multiple-shadows)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `text-shadow` property adds shadow effects behind text. It can control horizontal offset, vertical offset, blur radius, and shadow color.

## 2. সহজ বাংলা Explanation

- `text-shadow` text-এর পেছনে shadow তৈরি করে।
- এর মাধ্যমে shadow কতটা ডানে, নিচে, blur হবে এবং কোন color হবে তা নির্ধারণ করা যায়।

## 3. Syntax

```css
selector {
  text-shadow: horizontal-offset vertical-offset blur-radius color;
}
```

## 4. Code Example

### HTML
```html
<h1 class="heading">CSS Mastery</h1>
```

### CSS
```css
.heading {
  text-shadow: 2px 3px 5px gray;
}
```

## 5. Expected Output

The heading will have a soft gray shadow shifted `2px` right and `3px` down.

## 6. Multiple Shadows

```css
h1 {
  text-shadow:
    2px 2px 3px gray,
    0 0 8px lightblue;
}
```

## 7. Real-Life Use Cases

- Hero headings.
- Decorative text.
- Highlighting text on images.
- Logo effects.

## 8. Common Mistakes

- Using too much blur.
- Making text difficult to read.
- Using a strong shadow on every element.

## 9. Interview Questions

**Q1. What is `text-shadow`?**  
It adds shadow effects behind text.

**Q2. What values are used in `text-shadow`?**  
Horizontal offset, vertical offset, optional blur radius, and color.

**Q3. Can `text-shadow` have multiple shadows?**  
Yes, comma-separated shadows can be used.

## 10. Practice Problems

1. Add a soft shadow to a heading.
2. Create a blue glowing text effect.
3. Apply two shadows to a title.
