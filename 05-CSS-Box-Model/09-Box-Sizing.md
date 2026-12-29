# 📦 09. Box Sizing

> **Summary:** `box-sizing` controls whether `width` and `height` apply only to the content area (`content-box`, the default) or include content, padding, and border (`border-box`).

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Content-Box Example](#4-content-box-example)
- [5. Border-Box Example](#5-border-box-example)
- [6. Common Global Reset](#6-common-global-reset)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `box-sizing` property determines how an element's declared `width` and `height` are calculated.

Two important values:
- **`content-box`** — `width` and `height` apply to content only.
- **`border-box`** — `width` and `height` include content, padding, and border.

The default value is `content-box`.

## 2. সহজ বাংলা Explanation

- `box-sizing` ঠিক করে CSS-এ দেওয়া `width` ও `height`-এর মধ্যে padding এবং border থাকবে কি না।
- `content-box` হলে padding ও border আলাদা করে যোগ হয়।
- `border-box` হলে `width` ও `height`-এর মধ্যেই content, padding, border অন্তর্ভুক্ত থাকে।

## 3. Syntax

```css
.box {
  box-sizing: border-box;
}
```

## 4. Content-Box Example

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
  box-sizing: content-box;
}
```

Total width:

```text
300 + 40 + 10 = 350px
```

## 5. Border-Box Example

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
  box-sizing: border-box;
}
```

Total width remains `300px`. Content width:

```text
300 - 40 - 10 = 250px
```

## 6. Common Global Reset

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

This makes width calculations easier for most layout work.

## 7. Real-Life Use Cases

- Responsive layout.
- Grid and Flexbox items.
- Form inputs.
- Cards with consistent width.
- Preventing unexpected element overflow.

## 8. Common Mistakes

- Forgetting that `content-box` is the default.
- Assuming `border-box` width means content gets the full declared width.
- Applying `box-sizing` only to some elements and getting inconsistent calculations.

## 9. Interview Questions

**Q1. What is `box-sizing`?**  
A property that determines how `width` and `height` are calculated.

**Q2. What is the difference between `content-box` and `border-box`?**  
`content-box` excludes padding and border from declared dimensions; `border-box` includes them.

**Q3. Why is `border-box` commonly used?**  
It makes element dimensions more predictable and easier to manage.

## 10. Practice Problems

1. Calculate total width using `content-box`.
2. Calculate content width using `border-box`.
3. Apply a universal `border-box` reset to a webpage.
