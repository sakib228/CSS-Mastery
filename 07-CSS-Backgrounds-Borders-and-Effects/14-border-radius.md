# 🎨 14. CSS Border Radius

> **Summary:** `border-radius` rounds an element's corners using lengths or percentages—supporting per-corner properties, clockwise shorthand, `50%` circles on equal dimensions, and pill buttons.

## 📚 Table of Contents
- [1. What is Border Radius?](#1-what-is-border-radius)
- [2. Syntax](#2-syntax)
- [3. Basic Example](#3-basic-example)
- [4. Individual Corners](#4-individual-corners)
- [5. Shorthand](#5-shorthand)
- [6. Create a Circle](#6-create-a-circle)
- [7. Pill Shape](#7-pill-shape)
- [8. সহজ বাংলা Explanation](#8-সহজ-বাংলা-explanation)
- [9. Real-world Use Cases](#9-real-world-use-cases)
- [10. Common Mistakes](#10-common-mistakes)
- [11. Interview Questions](#11-interview-questions)
- [12. Practice Problems](#12-practice-problems)

---

## 1. What is Border Radius?

The `border-radius` property rounds the corners of an element's border box.

## 2. Syntax

```css
selector {
    border-radius: value;
}
```

## 3. Basic Example

```css
.card {
    width: 250px;
    padding: 20px;
    border: 2px solid black;
    border-radius: 10px;
}
```

## 4. Individual Corners

```css
.box {
    border-top-left-radius: 10px;
    border-top-right-radius: 20px;
    border-bottom-right-radius: 30px;
    border-bottom-left-radius: 40px;
}
```

## 5. Shorthand

```css
.box {
    border-radius: 10px 20px 30px 40px;
}
```

Order: top-left, top-right, bottom-right, bottom-left.

## 6. Create a Circle

```css
.circle {
    width: 150px;
    height: 150px;
    background-color: royalblue;
    border-radius: 50%;
}
```

For a true circle, use equal width and height.

## 7. Pill Shape

```css
.button {
    padding: 12px 25px;
    border-radius: 999px;
}
```

## 8. সহজ বাংলা Explanation

- `border-radius` দিয়ে element-এর corner গোল করা যায়।
- `50%` ব্যবহার করে equal width ও height-এর element-কে circle বানানো যায়।

## 9. Real-world Use Cases

- Rounded cards.
- Buttons.
- Profile pictures.
- Avatars.
- Input fields.
- Badges.

## 10. Common Mistakes

- Circle তৈরির সময় unequal width ও height ব্যবহার করা।
- চারটি corner-এর order ভুল করা।
- খুব বেশি radius দিয়ে design নষ্ট করা।

## 11. Interview Questions

**Q1. What is `border-radius`?**  
A CSS property that rounds the corners of an element's outer border edge (and clips its background/overflow accordingly).

**Q2. How do you create a circle?**  
Give an element equal `width` and `height` and set `border-radius: 50%`.

**Q3. What is the order of four `border-radius` values?**  
Clockwise from the top-left: `top-left`, `top-right`, `bottom-right`, `bottom-left`.

## 12. Practice Problems

1. Create a card with `12px` rounded corners.
2. Create a circular profile image.
3. Create a pill-shaped button.
