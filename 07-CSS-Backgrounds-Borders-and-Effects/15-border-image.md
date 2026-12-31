# 🎨 15. CSS Border Image

> **Summary:** `border-image` replaces standard line borders with an image or CSS gradient—sliced into corners, edges, and center via `border-image-slice` and tiled or stretched with `border-image-repeat`.

## 📚 Table of Contents
- [1. What is Border Image?](#1-what-is-border-image)
- [2. Why Do We Use It?](#2-why-do-we-use-it)
- [3. Syntax](#3-syntax)
- [4. Border Image Properties](#4-border-image-properties)
- [5. Basic Example](#5-basic-example)
- [6. Using Gradient](#6-using-gradient)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What is Border Image?

The `border-image` property allows an image or gradient to be used as an element's border.

## 2. Why Do We Use It?

- To create decorative borders.
- To use custom border designs.
- To create unique UI components.

## 3. Syntax

```css
selector {
    border: 10px solid transparent;
    border-image: url("border.png") 30 stretch;
}
```

## 4. Border Image Properties

| Property | Description |
| :--- | :--- |
| `border-image-source` | Defines the image or gradient. |
| `border-image-slice` | Defines how the image is divided. |
| `border-image-width` | Defines border image width. |
| `border-image-outset` | Extends the border image beyond the border box. |
| `border-image-repeat` | Controls how the image is repeated or stretched. |

## 5. Basic Example

```css
.box {
    border: 12px solid transparent;

    border-image-source: url("border.png");
    border-image-slice: 30;
    border-image-width: 12px;
    border-image-repeat: stretch;
}
```

## 6. Using Gradient

```css
.box {
    border: 5px solid;
    border-image: linear-gradient(
        to right,
        red,
        blue
    ) 1;
}
```

## 7. সহজ বাংলা Explanation

- সাধারণ border-এর পরিবর্তে image বা gradient দিয়ে border তৈরি করতে `border-image` ব্যবহার করা হয়।
- `border-image-slice` image-এর কোন অংশ border তৈরিতে ব্যবহার হবে তা নির্ধারণ করে।

## 8. Real-world Use Cases

- Decorative cards.
- Special UI frames.
- Creative landing pages.
- Custom design elements.

## 9. Common Mistakes

- `border` বা `border-width` না দেওয়া।
- `border-image-slice` ভুল নির্ধারণ করা।
- সাধারণ border-এর মতো সব corner behavior আশা করা (যেমন `border-radius` দিয়ে `border-image` সবসময় প্রত্যাশিতভাবে clip না হওয়া)।

## 10. Interview Questions

**Q1. What is `border-image`?**  
A CSS shorthand property that draws a custom image or gradient around an element's border area instead of a standard solid/dashed stroke.

**Q2. What does `border-image-slice` do?**  
It divides the source image into a 3×3 grid (four corners, four edges, and a center) to determine which regions form the border.

**Q3. Can gradients be used as border images?**  
Yes—functions like `linear-gradient()`, `radial-gradient()`, and `conic-gradient()` work as `border-image-source` values.

## 11. Practice Problems

1. Create a box with an image border.
2. Create a gradient border.
3. Experiment with `stretch`, `repeat`, and `round`.
