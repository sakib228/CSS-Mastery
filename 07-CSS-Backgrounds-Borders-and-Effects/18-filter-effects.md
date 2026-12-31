# 🎨 18. CSS Filter Effects

> **Summary:** The `filter` property applies composited visual functions—such as `blur()`, `grayscale()`, `brightness()`, `contrast()`, and `drop-shadow()`—to elements and transparent shapes, including smooth hover transitions.

## 📚 Table of Contents
- [1. What is CSS Filter?](#1-what-is-css-filter)
- [2. Why Do We Use It?](#2-why-do-we-use-it)
- [3. Syntax](#3-syntax)
- [4. Common Filter Functions](#4-common-filter-functions)
- [5. Blur Example](#5-blur-example)
- [6. Grayscale Example](#6-grayscale-example)
- [7. Brightness Example](#7-brightness-example)
- [8. Multiple Filters](#8-multiple-filters)
- [9. Hover Effect](#9-hover-effect)
- [10. Drop Shadow](#10-drop-shadow)
- [11. সহজ বাংলা Explanation](#11-সহজ-বাংলা-explanation)
- [12. Real-world Use Cases](#12-real-world-use-cases)
- [13. Common Mistakes](#13-common-mistakes)
- [14. Interview Questions](#14-interview-questions)
- [15. Practice Problems](#15-practice-problems)

---

## 1. What is CSS Filter?

The `filter` property applies visual effects to an element, such as blur, brightness, contrast, grayscale, and more.

## 2. Why Do We Use It?

- To edit images using CSS.
- To create visual effects.
- To improve UI appearance.
- To create hover animations.

## 3. Syntax

```css
selector {
    filter: function(value);
}
```

## 4. Common Filter Functions

| Function | Description |
| :--- | :--- |
| `blur()` | Blurs the element. |
| `brightness()` | Changes brightness. |
| `contrast()` | Changes contrast. |
| `grayscale()` | Converts colors to gray. |
| `sepia()` | Applies a sepia effect. |
| `saturate()` | Changes color saturation. |
| `hue-rotate()` | Rotates colors. |
| `invert()` | Inverts colors. |
| `opacity()` | Applies filter-based opacity. |
| `drop-shadow()` | Adds a shadow based on the element's shape. |

## 5. Blur Example

```css
img {
    filter: blur(3px);
}
```

## 6. Grayscale Example

```css
img {
    filter: grayscale(100%);
}
```

## 7. Brightness Example

```css
img {
    filter: brightness(150%);
}
```

## 8. Multiple Filters

```css
img {
    filter: grayscale(50%) brightness(120%) contrast(110%);
}
```

## 9. Hover Effect

```css
img {
    filter: grayscale(100%);
    transition: filter 0.3s ease;
}

img:hover {
    filter: grayscale(0%);
}
```

## 10. Drop Shadow

```css
.logo {
    filter: drop-shadow(4px 4px 5px gray);
}
```

**Note:** `drop-shadow()` follows the rendered shape's transparency, while `box-shadow` shadows the element's box.

## 11. সহজ বাংলা Explanation

`filter` দিয়ে image বা element-এর visual appearance পরিবর্তন করা যায়।

- `blur()` image ঝাপসা করে।
- `grayscale()` সাদা-কালো করে।
- `brightness()` আলো বাড়ায় বা কমায়।
- `contrast()` contrast পরিবর্তন করে।

## 12. Real-world Use Cases

- Image galleries.
- Profile images.
- Hover animations.
- Background effects.
- Logo shadows.

## 13. Common Mistakes

- `blur`-এর value বেশি ব্যবহার করা।
- একাধিক filter-এর order উপেক্ষা করা।
- সব browser ও device-এ একই performance আশা করা।

## 14. Interview Questions

**Q1. What is the CSS `filter` property?**  
A CSS property that applies graphical effects—such as blurring, color shifting, or shape shadows—to an element before it is displayed.

**Q2. What does `grayscale()` do?**  
It desaturates an element toward monochrome gray, from `0%` (unchanged) to `100%` (fully grayscale).

**Q3. What is the difference between `blur()` and `brightness()`?**  
`blur()` softens edges with a Gaussian blur radius, whereas `brightness()` scales the overall luminance up or down.

**Q4. What is the difference between `drop-shadow()` and `box-shadow`?**  
`box-shadow` casts shadows around the rectangular element box (and supports `inset` and spread), whereas `drop-shadow()` follows the non-transparent alpha silhouette of images, SVGs, or icons.

## 15. Practice Problems

1. Make an image grayscale.
2. Increase image brightness.
3. Apply blur to an image.
4. Create a grayscale-to-color hover effect.
