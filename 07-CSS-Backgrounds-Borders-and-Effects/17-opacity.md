# 🎨 17. CSS Opacity

> **Summary:** `opacity` controls the transparency of an element and all of its descendants from `0` (invisible) to `1` (opaque) without removing it from layout—unlike `rgba()` or `hsla()`, which only fade the specific color channel.

## 📚 Table of Contents
- [1. What is Opacity?](#1-what-is-opacity)
- [2. Syntax](#2-syntax)
- [3. Opacity Values](#3-opacity-values)
- [4. Basic Example](#4-basic-example)
- [5. Hover Effect](#5-hover-effect)
- [6. Opacity vs RGBA](#6-opacity-vs-rgba)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What is Opacity?

The `opacity` property controls the transparency level of an entire element, including its content and descendants.

## 2. Syntax

```css
selector {
    opacity: value;
}
```

## 3. Opacity Values

| Value | Meaning |
| :--- | :--- |
| `0` | Fully transparent. |
| `0.25` | 25% opaque. |
| `0.5` | 50% opaque. |
| `0.75` | 75% opaque. |
| `1` | Fully opaque. |

## 4. Basic Example

```css
.box {
    width: 200px;
    height: 150px;
    background-color: red;
    opacity: 0.5;
}
```

## 5. Hover Effect

```css
.button {
    background-color: royalblue;
    color: white;
    opacity: 1;
}

.button:hover {
    opacity: 0.7;
}
```

## 6. Opacity vs RGBA

```css
.box1 {
    background-color: rgba(255, 0, 0, 0.5);
}

.box2 {
    background-color: red;
    opacity: 0.5;
}
```

**Important Difference:**
- `opacity` affects the entire element and its contents.
- RGBA alpha affects the background color only, not the text or other content.

## 7. সহজ বাংলা Explanation

`opacity` দিয়ে element কতটা transparent হবে তা নির্ধারণ করা হয়। `opacity: 0` দিলে element পুরোপুরি transparent হয়, আর `opacity: 1` দিলে সম্পূর্ণ visible থাকে।

## 8. Real-world Use Cases

- Disabled-looking UI elements.
- Hover effects.
- Decorative overlays.
- Faded images.

## 9. Common Mistakes

- `opacity: 0` মানেই element layout থেকে সরিয়ে যাবে ভাবা; এটি layout-এ জায়গা ধরে রাখে।
- Parent-এর `opacity` কমালে child text-ও transparent হয়ে যায়—এটা ভুলে যাওয়া।
- শুধু background transparent করতে `opacity` ব্যবহার করা।

## 10. Interview Questions

**Q1. What is `opacity`?**  
A CSS property that sets the transparency level of an element and all of its nested descendants as a single composited layer.

**Q2. What is the range of `opacity`?**  
From `0` (completely transparent) to `1` (completely opaque), with decimal values in between (or percentages in modern CSS).

**Q3. What is the difference between `opacity` and RGBA?**  
`opacity` fades the whole element including text, borders, and children, while `rgba()` (or `hsla()`) only applies alpha transparency to that specific color property.

**Q4. Does `opacity` remove an element from the document flow?**  
No—the element still occupies its normal layout space and remains interactive unless paired with `pointer-events: none` or `visibility: hidden`.

## 11. Practice Problems

1. Make a box 50% transparent.
2. Create an image hover opacity effect.
3. Compare `opacity` and `rgba()` using text inside a box.
