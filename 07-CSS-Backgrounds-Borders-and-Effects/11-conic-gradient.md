# 🎨 11. CSS Conic Gradient

> **Summary:** `conic-gradient()` sweeps colors rotationally around a center point—supporting custom start angles (`from`), origins (`at`), and crisp color-stop ranges for pie charts, color wheels, and radial gauges.

## 📚 Table of Contents
- [1. What is Conic Gradient?](#1-what-is-conic-gradient)
- [2. Syntax](#2-syntax)
- [3. Basic Example](#3-basic-example)
- [4. Starting Angle](#4-starting-angle)
- [5. Center Position](#5-center-position)
- [6. Creating a Pie Chart Style](#6-creating-a-pie-chart-style)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What is Conic Gradient?

A conic gradient creates a color transition around a central point, rotating through an angle.

## 2. Syntax

```css
selector {
    background-image: conic-gradient(color1, color2);
}
```

## 3. Basic Example

```css
.box {
    width: 250px;
    height: 250px;
    background-image: conic-gradient(red, yellow, green, blue, red);
}
```

## 4. Starting Angle

```css
.box {
    background-image: conic-gradient(
        from 45deg,
        red,
        yellow,
        green,
        blue
    );
}
```

## 5. Center Position

```css
.box {
    background-image: conic-gradient(
        at center,
        red,
        yellow,
        blue
    );
}
```

## 6. Creating a Pie Chart Style

```css
.pie-chart {
    width: 200px;
    height: 200px;
    border-radius: 50%;

    background-image: conic-gradient(
        red 0% 25%,
        blue 25% 60%,
        green 60% 100%
    );
}
```

## 7. সহজ বাংলা Explanation

- Conic gradient-এ কেন্দ্রের চারপাশে ঘুরে ঘুরে রং পরিবর্তিত হয়।
- Pie chart-এর মতো design তৈরিতে এটি ব্যবহার করা যায়।

## 8. Real-world Use Cases

- Pie chart designs.
- Color wheels.
- Circular progress decorations.
- Decorative backgrounds.

## 9. Common Mistakes

- Conic ও radial gradient গুলিয়ে ফেলা।
- `border-radius: 50%` ছাড়া pie-chart shape তৈরি করতে চেষ্টা করা।
- Color stop percentage-এর মোট range ভুল করা।

## 10. Interview Questions

**Q1. What is a conic gradient?**  
A CSS gradient whose color stops are positioned around a central point rather than radiating outward along a radius.

**Q2. How is it different from a radial gradient?**  
Radial gradients radiate colors outward from the center to the edges, whereas conic gradients sweep colors rotationally around the center angle.

**Q3. Can conic gradients create pie-chart-style designs?**  
Yes—by pairing sharp two-position percentage stops (such as `0% 25%`, `25% 60%`) with `border-radius: 50%`.

## 11. Practice Problems

1. Create a conic gradient with four colors.
2. Create a pie-chart-style circle.
3. Change the starting angle to `90deg`.
