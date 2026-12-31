# 🎨 10. CSS Radial Gradient

> **Summary:** `radial-gradient()` radiates colors outward from a center point in an elliptical (default) or circular shape, supporting custom `at <position>` origins and percentage/length color stops.

## 📚 Table of Contents
- [1. What is Radial Gradient?](#1-what-is-radial-gradient)
- [2. Syntax](#2-syntax)
- [3. Basic Example](#3-basic-example)
- [4. Shape Options](#4-shape-options)
- [5. Position Control](#5-position-control)
- [6. Color Stops](#6-color-stops)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What is Radial Gradient?

A radial gradient creates a color transition that spreads outward from a central point.

## 2. Syntax

```css
selector {
    background-image: radial-gradient(color1, color2);
}
```

## 3. Basic Example

```css
.box {
    width: 300px;
    height: 300px;
    background-image: radial-gradient(red, yellow);
}
```

## 4. Shape Options

```css
.circle {
    background-image: radial-gradient(circle, red, blue);
}

.ellipse {
    background-image: radial-gradient(ellipse, red, blue);
}
```

`ellipse` is the default shape.

## 5. Position Control

```css
.box {
    background-image: radial-gradient(
        circle at top left,
        red,
        blue
    );
}
```

## 6. Color Stops

```css
.box {
    background-image: radial-gradient(
        circle,
        yellow 0%,
        orange 40%,
        red 100%
    );
}
```

## 7. সহজ বাংলা Explanation

- Radial gradient-এ একটি কেন্দ্র থেকে চারদিকে রং ছড়িয়ে পড়ে।
- এটি সাধারণত circular বা elliptical shape তৈরি করে।

## 8. Real-world Use Cases

- Glowing backgrounds.
- Decorative circles.
- Spotlight effects.
- Product highlights.

## 9. Common Mistakes

- `circle` ও `ellipse`-এর পার্থক্য না বোঝা।
- Center position ভুল নির্ধারণ করা।
- Color stops-এর percentage ভুল দেওয়া।

## 10. Interview Questions

**Q1. What is a radial gradient?**  
A CSS gradient that transitions colors outward from a central origin point.

**Q2. What is the default radial gradient shape?**  
`ellipse`.

**Q3. How do you change its center position?**  
Use the `at <position>` clause—for example, `radial-gradient(circle at top left, red, blue)` or `radial-gradient(circle at 25% 75%, red, blue)`.

## 11. Practice Problems

1. Create a circular radial gradient.
2. Create an elliptical gradient.
3. Set the gradient center to the top-right.
