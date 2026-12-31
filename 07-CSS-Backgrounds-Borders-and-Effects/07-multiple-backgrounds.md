# 🎨 07. CSS Multiple Backgrounds

> **Summary:** CSS lets you stack comma-separated background layers on a single element—the first layer renders on top—with matching comma-separated repeats, positions, sizes, or shorthand syntax.

## 📚 Table of Contents
- [1. What are Multiple Backgrounds?](#1-what-are-multiple-backgrounds)
- [2. Why Do We Use Them?](#2-why-do-we-use-them)
- [3. Syntax](#3-syntax)
- [4. Example](#4-example)
- [5. Important Rule](#5-important-rule)
- [6. Background Shorthand](#6-background-shorthand)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What are Multiple Backgrounds?

CSS allows us to apply multiple background images to a single element.

## 2. Why Do We Use Them?

- To combine patterns and images.
- To add decorative layers.
- To create complex hero sections.
- To avoid unnecessary extra HTML elements.

## 3. Syntax

```css
selector {
    background-image: url("image1.png"), url("image2.jpg");
}
```

## 4. Example

```css
.hero {
    height: 400px;

    background-image:
        url("logo.png"),
        url("background.jpg");

    background-repeat:
        no-repeat,
        no-repeat;

    background-position:
        top right,
        center;

    background-size:
        100px,
        cover;
}
```

## 5. Important Rule

The first listed background image is drawn on top of the following images. In this example, `logo.png` appears above `background.jpg`.

## 6. Background Shorthand

```css
.hero {
    background:
        url("logo.png") no-repeat top right / 100px,
        url("background.jpg") no-repeat center / cover;
}
```

## 7. সহজ বাংলা Explanation

একটি element-এর মধ্যে একাধিক background image ব্যবহার করা যায়। Comma দিয়ে image আলাদা করতে হয়। প্রথম image উপরে থাকে এবং পরের image নিচে থাকে।

## 8. Real-world Use Cases

- Hero sections with decorative shapes.
- Layered patterns.
- Landing pages.
- Complex backgrounds.

## 9. Common Mistakes

- Comma দিতে ভুলে যাওয়া।
- Image-এর layer order ভুল বোঝা।
- Multiple backgrounds-এর সঙ্গে property values-এর order মিলিয়ে না রাখা।

## 10. Interview Questions

**Q1. Can an element have multiple background images?**  
Yes, by providing comma-separated image layers in `background-image` or the `background` shorthand.

**Q2. Which background image appears on top?**  
The first listed image in the comma-separated stack renders on top of subsequent layers.

**Q3. How do you control each background separately?**  
Supply matching comma-separated lists for `background-repeat`, `background-position`, `background-size`, and other background properties, or define each layer in the `background` shorthand.

## 11. Practice Problems

1. Add two background images to one section.
2. Place a small logo over a large background.
3. Create a layered hero background.
