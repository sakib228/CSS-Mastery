# 🎨 02. CSS Background Image

> **Summary:** `background-image` places one or more images behind an element's content via `url()`, ideally paired with a `background-color` fallback and reserved for decorative/presentational backdrops rather than content images.

## 📚 Table of Contents
- [1. What is Background Image?](#1-what-is-background-image)
- [2. Why Do We Use It?](#2-why-do-we-use-it)
- [3. Syntax](#3-syntax)
- [4. Example](#4-example)
- [5. Expected Output](#5-expected-output)
- [6. Add a Background Color Fallback](#6-add-a-background-color-fallback)
- [7. সহজ বাংলা Explanation](#7-সহজ-বাংলা-explanation)
- [8. Real-world Use Cases](#8-real-world-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. What is Background Image?

The `background-image` property places an image behind an element's content.

## 2. Why Do We Use It?

- To create hero sections.
- To add decorative images.
- To create banners.
- To improve visual appearance.

## 3. Syntax

```css
selector {
    background-image: url("image.jpg");
}
```

## 4. Example

### HTML
```html
<section class="hero">
    <h1>Welcome to My Website</h1>
</section>
```

### CSS
```css
.hero {
    height: 400px;
    background-image: url("images/hero.jpg");
}
```

## 5. Expected Output

A `400px`-tall section displaying the specified image behind its content.

## 6. Add a Background Color Fallback

```css
.hero {
    height: 400px;
    background-color: #333;
    background-image: url("images/hero.jpg");
}
```

If the image cannot load, the background color can still appear.

## 7. সহজ বাংলা Explanation

- `background-image` দিয়ে HTML element-এর background হিসেবে image ব্যবহার করা যায়।
- `url()`-এর মধ্যে image-এর path দিতে হয়।

## 8. Real-world Use Cases

- Website hero banners.
- Landing pages.
- Promotional sections.
- Decorative backgrounds.

## 9. Common Mistakes

- Incorrect image path.
- Forgetting quotation marks around the URL.
- Using a very large image unnecessarily.
- Assuming a background image provides meaningful alternative text. For meaningful content images, use an HTML `<img>` with suitable `alt` text.

## 10. Interview Questions

**Q1. What is `background-image`?**  
A CSS property that sets one or more images as the background of an element.

**Q2. How do you add an image as a background?**  
Use `background-image: url("path/to/image.jpg");` (and optionally a `background-color` fallback).

**Q3. What is the difference between `<img>` and a CSS background image?**  
`<img>` is part of the document content with semantic `alt` text and layout sizing, whereas `background-image` is primarily decorative and has no built-in alternative text.

## 11. Practice Problems

1. Add a background image to a hero section.
2. Add a background color fallback.
3. Create a banner with heading text over an image.
