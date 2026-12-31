# 🎨 04. CSS Background Position

> **Summary:** `background-position` sets the initial placement of a background image inside an element's background positioning area using keywords, percentages, or lengths (horizontal first, vertical second).

## 📚 Table of Contents
- [1. What is Background Position?](#1-what-is-background-position)
- [2. Syntax](#2-syntax)
- [3. Common Values](#3-common-values)
- [4. Example](#4-example)
- [5. Using Percentage](#5-using-percentage)
- [6. Using Pixels](#6-using-pixels)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What is Background Position?

The `background-position` property controls the starting position of a background image inside an element.

## 2. Syntax

```css
selector {
    background-position: horizontal vertical;
}
```

## 3. Common Values

| Value | Meaning |
| :--- | :--- |
| `left top` | Top-left |
| `center center` | Center |
| `right bottom` | Bottom-right |
| `left center` | Middle-left |
| `right center` | Middle-right |

## 4. Example

```css
.hero {
    height: 400px;
    background-image: url("hero.jpg");
    background-repeat: no-repeat;
    background-position: center;
}
```

## 5. Using Percentage

```css
.hero {
    background-position: 50% 50%;
}
```

## 6. Using Pixels

```css
.hero {
    background-position: 20px 40px;
}
```

The first value controls horizontal position; the second controls vertical position.

## 7. সহজ বাংলা Explanation

- Background image element-এর কোন জায়গায় থাকবে, সেটা `background-position` দিয়ে control করা হয়।
- `center` দিলে image মাঝখানে থাকবে। `right top` দিলে উপরের ডানদিকে থাকবে।

## 8. Real-world Use Cases

- Hero image positioning.
- Product image backgrounds.
- Decorative image placement.
- Banner design.

## 9. Common Mistakes

- Horizontal এবং vertical value-এর order ভুল করা।
- `background-position`-কে `background-size` ভেবে নেওয়া।
- Image crop হওয়ার বিষয়টি বিবেচনা না করা।

## 10. Interview Questions

**Q1. What does `background-position` do?**  
It controls the starting position of a background image within its element.

**Q2. What does `center center` mean?**  
It centers the background image both horizontally and vertically (`50% 50%`).

**Q3. Can we use percentages and pixels?**  
Yes—along with keyword pairs, percentages, and length units (like `px` or `rem`).

## 11. Practice Problems

1. Position an image at the center.
2. Position an image at the top-right.
3. Position an image using percentages.
