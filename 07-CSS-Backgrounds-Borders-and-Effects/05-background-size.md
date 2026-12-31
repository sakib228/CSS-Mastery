# 🎨 05. CSS Background Size

> **Summary:** `background-size` scales a background image inside its element—`cover` fills the area (possibly cropping edges), while `contain` fits the entire image inside (possibly leaving empty space).

## 📚 Table of Contents
- [1. What is Background Size?](#1-what-is-background-size)
- [2. Syntax](#2-syntax)
- [3. Common Values](#3-common-values)
- [4. Cover Example](#4-cover-example)
- [5. Contain Example](#5-contain-example)
- [6. সহজ বাংলা Explanation](#6-সহজ-বাংলা-explanation)
- [7. Real-world Use Cases](#7-real-world-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. What is Background Size?

The `background-size` property controls the size of a background image.

## 2. Syntax

```css
selector {
    background-size: value;
}
```

## 3. Common Values

| Value | Description |
| :--- | :--- |
| `auto` | Original size or automatic sizing. |
| `cover` | Covers the entire element. |
| `contain` | Fits the complete image inside. |
| `100% 100%` | Stretches image to element dimensions. |
| `200px 150px` | Sets custom width and height. |

## 4. Cover Example

```css
.hero {
    height: 400px;
    background-image: url("hero.jpg");
    background-size: cover;
    background-position: center;
}
```

`cover` fills the element. Some parts of the image may be cropped.

## 5. Contain Example

```css
.box {
    width: 500px;
    height: 300px;
    background-image: url("logo.png");
    background-repeat: no-repeat;
    background-size: contain;
    background-position: center;
}
```

`contain` displays the complete image, but empty space may remain.

## 6. সহজ বাংলা Explanation

- `cover`: পুরো box ভরবে, কিন্তু image-এর কিছু অংশ কেটে যেতে পারে।
- `contain`: পুরো image দেখা যাবে, তবে box পুরোপুরি ভরবে এমন নিশ্চয়তা নেই।

## 7. Real-world Use Cases

- Hero backgrounds.
- Landing page banners.
- Card backgrounds.
- Promotional sections.

## 8. Common Mistakes

- `cover` ব্যবহার করলে image crop হতে পারে—এটা না বোঝা।
- `contain` ব্যবহার করে পুরো box ভরে যাবে আশা করা।
- Background image-এর জন্য element-এর height না দেওয়া।

## 9. Interview Questions

**Q1. What is `background-size`?**  
A CSS property that controls the dimensions and scaling of a background image.

**Q2. What is the difference between `cover` and `contain`?**  
`cover` scales the image to completely cover the container (preserving aspect ratio, possibly cropping), whereas `contain` scales it so the whole image fits inside (preserving aspect ratio, possibly leaving gaps).

**Q3. Does `cover` crop an image?**  
Yes, if the image's aspect ratio differs from the element's aspect ratio, overflowing edges are cropped.

## 10. Practice Problems

1. Make a hero background cover the entire section.
2. Display a complete logo using `contain`.
3. Set a custom background image size.
