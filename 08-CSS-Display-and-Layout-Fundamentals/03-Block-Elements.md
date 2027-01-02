# 🧱 03. CSS Block Elements

> **Summary:** Block-level boxes start on a new line, fill available inline width by default, accept explicit `width`/`height` and all-side margins/padding, and can be toggled via `display: block` without altering HTML semantics.

## 📚 Table of Contents
- [1. What Are Block Elements?](#1-what-are-block-elements)
- [2. Characteristics](#2-characteristics)
- [3. Common Block Elements](#3-common-block-elements)
- [4. Width and Height](#4-width-and-height)
- [5. Margin and Padding](#5-margin-and-padding)
- [6. Display Block](#6-display-block)
- [7. Code Example](#7-code-example)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Are Block Elements?

**English Explanation:**  
Block-level elements generally start on a new line and create a block-level box in the layout.

**সহজ বাংলা Explanation:**  
Block element সাধারণত নতুন line থেকে শুরু হয় এবং available জায়গার পুরো width নিতে পারে।

**Example:**

```html
<div>First Box</div>
<div>Second Box</div>
```

## 2. Characteristics

- Usually starts on a new line.
- Usually takes the available inline space.
- Supports `width` and `height`.
- Supports `margin` and `padding`.
- Can contain inline content and, depending on its content model, other elements.

## 3. Common Block Elements

Examples of commonly block-level elements in normal CSS styling:

| Element | Purpose |
| :--- | :--- |
| `<div>` | Generic container. |
| `<p>` | Paragraph. |
| `<h1>` to `<h6>` | Headings. |
| `<section>` | Thematic section. |
| `<article>` | Self-contained content. |
| `<header>` | Header content. |
| `<footer>` | Footer content. |
| `<main>` | Main content. |
| `<ul>` | Unordered list. |
| `<ol>` | Ordered list. |
| `<form>` | Form container. |

**Note:** The default display behavior comes from browser styles and can be changed using CSS.

## 4. Width and Height

Block boxes can have explicit `width` and `height`.

```css
.box {
  width: 300px;
  height: 150px;
  background-color: skyblue;
}
```

The default `width: auto` generally makes a block box fill the available inline space, subject to its containing block and other sizing constraints.

## 5. Margin and Padding

```css
.box {
  width: 300px;
  padding: 20px;
  margin: 30px;
  background-color: lightblue;
}
```

- **Padding:** Space inside the border.
- **Margin:** Space outside the border.

## 6. Display Block

Any suitable element can be given block display behavior.

```html
<span class="box">Hello</span>
<span class="box">World</span>
```

```css
.box {
  display: block;
  background-color: lightgreen;
  padding: 15px;
  margin-bottom: 10px;
}
```

Now the spans behave as block-level boxes.

## 7. Code Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Block Elements</title>

  <style>
    .box {
      width: 300px;
      padding: 20px;
      margin-bottom: 15px;
      background-color: lightblue;
      border: 2px solid steelblue;
    }
  </style>
</head>
<body>

  <h1>Block Elements</h1>

  <div class="box">First Box</div>
  <div class="box">Second Box</div>
  <div class="box">Third Box</div>

</body>
</html>
```

**Expected Output:**  
Three boxes will appear vertically, each with a width of `300px` plus padding and border under the default `content-box` sizing model.

## 8. Common Mistakes

- Assuming every HTML element is block-level.
- Forgetting the `box-sizing` model.
- Confusing `padding` with `margin`.
- Using `display: block` unnecessarily.
- Assuming `width` always means total outer width.

## 9. Interview Questions

**Q1. What is a block-level element?**  
An element whose outer display generates a block box that starts on a new line and stacks vertically in normal flow.

**Q2. What are common block elements?**  
`<div>`, `<p>`, `<h1>`–`<h6>`, `<section>`, `<article>`, `<header>`, `<footer>`, `<main>`, `<ul>`, `<ol>`, and `<form>`.

**Q3. Do block elements support width and height?**  
Yes—both `width` and `height` (as well as `min-*` and `max-*`) apply directly to block boxes.

**Q4. What is the default width behavior of a block box?**  
With `width: auto`, it expands to fill the available inline width of its containing block.

**Q5. Can inline elements become block-level?**  
Yes—setting `display: block` changes their layout box behavior, though HTML content-model rules still apply.

**Q6. What is the difference between margin and padding?**  
`padding` creates space inside the border around the content, while `margin` creates outer spacing between the element's border and neighboring elements.

**Q7. Does `display: block` always make an element semantic?**  
No—visual layout does not change HTML semantics; a `<div>` with `display: block` still lacks landmark or document meaning.

## 10. Practice Problems

1. Create five block boxes.
2. Give each box a different background.
3. Set `width` and `height`.
4. Add `margin` and `padding`.
5. Convert a `<span>` into a block element.
6. Test `box-sizing: border-box`.

## Quick Revision

- Block boxes generally start on new lines.
- They normally occupy available inline space.
- Width and height can be set.
- Margin and padding affect spacing.
- `display: block` changes layout behavior, not HTML meaning.
