# ↔️ 08. CSS Float Property

> **Summary:** `float` shifts an element to the left, right, or inline-start/end edge of its containing block so surrounding inline content wraps around it—best reserved for editorial text wrapping rather than full page layouts.

## 📚 Table of Contents
- [1. What Is Float?](#1-what-is-float)
- [2. Float Values](#2-float-values)
- [3. Float Left](#3-float-left)
- [4. Float Right](#4-float-right)
- [5. How Float Works](#5-how-float-works)
- [6. Practical Example](#6-practical-example)
- [7. Modern Alternatives](#7-modern-alternatives)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Is Float?

**English Explanation:**  
The CSS `float` property places an element toward the left or right side of its containing block, allowing surrounding inline content to wrap around it.

**সহজ বাংলা Explanation:**  
Float ব্যবহার করলে কোনো element container-এর left অথবা right পাশে চলে যায় এবং surrounding text সেটির চারপাশ দিয়ে flow করতে পারে। Float মূলত text wrapping এবং image-এর পাশে text রাখার জন্য useful।

## 2. Float Values

| Value | Meaning |
| :--- | :--- |
| `none` | Default; no floating. |
| `left` | Float to the left. |
| `right` | Float to the right. |
| `inline-start` | Float toward the inline start side. |
| `inline-end` | Float toward the inline end side. |

## 3. Float Left

```css
img {
  float: left;
  margin-right: 15px;
}
```

Image left side-এ থাকবে এবং text image-এর right side দিয়ে flow করবে।

## 4. Float Right

```css
img {
  float: right;
  margin-left: 15px;
}
```

Image right side-এ থাকবে এবং text image-এর left side দিয়ে flow করবে।

## 5. How Float Works

Float একটি element-কে normal flow-এর সাধারণ block placement থেকে সরিয়ে দেয়, তবে surrounding inline content তার চারপাশে wrap করতে পারে।

```html
<img src="student.jpg" alt="Student learning CSS">

<p>
  This paragraph will wrap around the floated image.
</p>
```

## 6. Practical Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CSS Float</title>

  <style>
    .image {
      width: 180px;
      height: 130px;
      float: left;
      margin-right: 15px;
      margin-bottom: 10px;
      background-color: lightblue;
    }

    .article {
      padding: 20px;
      background-color: #f2f2f2;
    }
  </style>
</head>
<body>

  <article class="article">
    <div class="image"></div>

    <h2>Learning CSS Float</h2>

    <p>
      CSS float allows text to wrap around an element.
      It was commonly used for article images and text wrapping.
      Modern page layouts usually use Flexbox or Grid.
    </p>
  </article>

</body>
</html>
```

**Expected Output:**  
The image-like box will float to the left and the paragraph text will wrap around it.

## 7. Modern Alternatives

For complete page layouts, use modern layout systems.

### Flexbox

```css
.container {
  display: flex;
  gap: 20px;
}
```

### Grid

```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
```

Use `float` when text wrapping around an image or another floated item is the intended effect.

## 8. Common Mistakes

- Using `float` to create every layout.
- Forgetting margins around floated images.
- Not understanding how following content wraps.
- Forgetting that a float can affect its container's height calculation.
- Confusing `float` with absolute positioning.

## 9. Interview Questions

**Q1. What is `float`?**  
A CSS property that pushes a box toward the left, right, or inline edge of its line/container so subsequent inline content wraps around it.

**Q2. What does `float: left` do?**  
It shifts the element to the left edge of its containing block, allowing surrounding text to flow along its right and bottom sides.

**Q3. What does `float: right` do?**  
It shifts the element to the right edge of its containing block, allowing surrounding text to flow along its left and bottom sides.

**Q4. Does `float` remove an element from normal flow?**  
It shifts the box out of standard block-stacking flow (and can cause parent height collapse if not cleared), while inline content still wraps around it—unlike `position: absolute`, which leaves no wrapping space.

**Q5. What happens to text around a floated image?**  
Inline text flows beside the floated box until it passes the float's bottom edge, then spans the full width again.

**Q6. When should `float` be used?**  
Primarily for editorial text wrapping around images, pull quotes, or drop caps.

**Q7. What are modern alternatives to `float` for page layouts?**  
CSS Flexbox (one-dimensional rows/columns) and CSS Grid (two-dimensional tracks and gaps).

## 10. Practice Problems

1. Float an image to the left.
2. Float another image to the right.
3. Add text around the image.
4. Add margin to prevent text touching the image.
5. Compare `float` with Flexbox.
6. Create an article with a floated image.

## Quick Revision

- Float moves an element toward a side.
- Inline content can wrap around floats.
- Float is useful for text wrapping.
- Flexbox and Grid are preferred for most modern page layouts.
