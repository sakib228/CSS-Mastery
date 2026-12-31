# 🎨 09. CSS Linear Gradient

> **Summary:** `linear-gradient()` transitions colors along a straight axis—defaulting from top to bottom—using directional keywords (`to right`, `to top left`), angles (`45deg`), and optional percentage/length color stops.

## 📚 Table of Contents
- [1. What is Linear Gradient?](#1-what-is-linear-gradient)
- [2. Syntax](#2-syntax)
- [3. Default Direction](#3-default-direction)
- [4. Direction Examples](#4-direction-examples)
- [5. Using Angles](#5-using-angles)
- [6. Multiple Color Stops](#6-multiple-color-stops)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What is Linear Gradient?

A linear gradient creates a smooth color transition along a straight line.

## 2. Syntax

```css
selector {
    background-image: linear-gradient(direction, color1, color2);
}
```

## 3. Default Direction

```css
.box {
    background-image: linear-gradient(red, blue);
}
```

By default, the gradient moves from top to bottom.

## 4. Direction Examples

```css
.top-bottom {
    background-image: linear-gradient(to bottom, red, blue);
}

.left-right {
    background-image: linear-gradient(to right, red, blue);
}

.right-left {
    background-image: linear-gradient(to left, red, blue);
}

.bottom-top {
    background-image: linear-gradient(to top, red, blue);
}
```

## 5. Using Angles

```css
.box {
    background-image: linear-gradient(45deg, red, blue);
}
```

## 6. Multiple Color Stops

```css
.box {
    background-image: linear-gradient(
        90deg,
        red 0%,
        orange 40%,
        yellow 70%,
        green 100%
    );
}
```

## 7. সহজ বাংলা Explanation

- Linear gradient-এ রং একটি সরল পথে পরিবর্তিত হয়।
- `to right` দিলে বাম থেকে ডানে এবং `to bottom` দিলে উপর থেকে নিচে রঙের পরিবর্তন হয়।

## 8. Real-world Use Cases

- Hero section backgrounds.
- Gradient buttons.
- Navigation highlights.
- Modern card designs.

## 9. Common Mistakes

- Direction ও angle গুলিয়ে ফেলা।
- Color stop-এর percentage ভুল ব্যবহার করা।
- Text-এর readability উপেক্ষা করা।

## 10. Interview Questions

**Q1. What is a linear gradient?**  
A CSS gradient that transitions colors smoothly along a straight line.

**Q2. What is the default direction?**  
Top to bottom (`to bottom`, equivalent to `180deg`).

**Q3. How can you define a gradient angle?**  
Pass an angle unit as the first argument, such as `45deg`, `90deg`, or `0.5turn`.

## 11. Practice Problems

1. Create a left-to-right gradient.
2. Create a 45-degree gradient.
3. Create a gradient with five colors.
