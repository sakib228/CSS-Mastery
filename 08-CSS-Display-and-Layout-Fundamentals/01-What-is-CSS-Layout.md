# 📐 01. What Is CSS Layout?

> **Summary:** CSS Layout controls how HTML elements are sized, spaced, and arranged in a page's box/flow model—spanning normal flow, multi-column text, Flexbox, and CSS Grid.

## 📚 Table of Contents
- [1. What Is CSS Layout?](#1-what-is-css-layout)
- [2. Why Do We Need CSS Layout?](#2-why-do-we-need-css-layout)
- [3. How CSS Layout Works](#3-how-css-layout-works)
- [4. CSS Display Property](#4-css-display-property)
- [5. Types of CSS Layout](#5-types-of-css-layout)
- [6. Layout Example](#6-layout-example)
- [7. Common Mistakes](#7-common-mistakes)
- [8. Interview Questions](#8-interview-questions)
- [9. Practice Problems](#9-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Is CSS Layout?

**English Explanation:**  
CSS Layout is the process of controlling how HTML elements are arranged, sized, and positioned on a webpage. CSS determines how elements occupy space and interact with surrounding elements.

**সহজ বাংলা Explanation:**  
HTML দিয়ে webpage-এর structure তৈরি করি, আর CSS Layout দিয়ে সেই elements কোথায় থাকবে, কতটুকু জায়গা নেবে এবং কীভাবে সাজানো থাকবে তা control করি।

**Example:**

```html
<div class="box">Hello CSS</div>
```

```css
.box {
  width: 200px;
  height: 100px;
  background-color: skyblue;
  padding: 20px;
}
```

এখানে CSS box-এর size, background এবং spacing control করছে।

## 2. Why Do We Need CSS Layout?

CSS Layout ব্যবহার করি:
- Elements সাজানোর জন্য।
- Content-এর width এবং height control করার জন্য।
- Proper spacing তৈরি করার জন্য।
- Responsive webpage তৈরি করার জন্য।
- Multiple columns তৈরি করার জন্য।
- Navigation এবং content sections সাজানোর জন্য।
- User-friendly interface তৈরি করার জন্য।

## 3. How CSS Layout Works

Browser HTML document পড়ার পর CSS rules প্রয়োগ করে layout তৈরি করে।

**Simplified process:**
1. Browser HTML parse করে।
2. HTML elements-এর structure তৈরি হয় এবং CSS styles apply হয়।
3. Browser elements-এর layout হিসাব করে।
4. Elements screen-এ render হয়।

প্রতিটি element layout-এর মধ্যে নিজের box তৈরি করে। এই box-এর size এবং positioning বিভিন্ন CSS property দ্বারা প্রভাবিত হয়।

## 4. CSS Display Property

`display` property নির্ধারণ করে একটি element layout-এ কীভাবে participate করবে।

```css
.box {
  display: block;
}
```

**Common values:**

| Value | Behavior |
| :--- | :--- |
| `block` | Block-level layout behavior. |
| `inline` | Inline-level layout behavior. |
| `inline-block` | Inline flow with block-like box sizing. |
| `none` | Element generates no box. |
| `flex` | Flexbox layout. |
| `grid` | Grid layout. |

এই Phase-এ মূলত `block`, `inline`, `inline-block`, `none` এবং related layout properties শিখবে।

## 5. Types of CSS Layout

### 5.1 Normal Flow
Browser-এর default layout behavior.

### 5.2 Flexbox
One-dimensional layout system.

```css
.container {
  display: flex;
}
```

### 5.3 CSS Grid
Two-dimensional layout system.

```css
.container {
  display: grid;
}
```

### 5.4 Multi-column Layout
Text/content একাধিক column-এ flow করানো যায়।

```css
.article {
  column-count: 2;
}
```

## 6. Layout Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CSS Layout</title>

  <style>
    .container {
      width: 80%;
      margin: 30px auto;
      padding: 20px;
      background-color: #f1f1f1;
    }

    .box {
      padding: 20px;
      margin-bottom: 15px;
      background-color: skyblue;
    }
  </style>
</head>
<body>

  <div class="container">
    <div class="box">Box One</div>
    <div class="box">Box Two</div>
    <div class="box">Box Three</div>
  </div>

</body>
</html>
```

**Expected Output:**  
তিনটি box container-এর ভিতরে vertically একটির নিচে আরেকটি থাকবে।

## 7. Common Mistakes

- Confusing CSS layout with styling.
- Using fixed widths everywhere.
- Ignoring responsive behavior.
- Using unnecessary positioning.
- Not understanding normal flow.
- Applying Flexbox or Grid without understanding basic layout behavior.

## 8. Interview Questions

**Q1. What is CSS layout?**  
The system of rules and models that determines element dimensions, spacing, flow, and placement on a page.

**Q2. Why do we need CSS layout?**  
To structure readable sections, responsive viewports, navigation bars, multi-column flows, and predictable spacing across screen sizes.

**Q3. What is the `display` property?**  
It specifies an element's outer and inner layout participation (such as `block`, `inline`, `inline-block`, `flex`, `grid`, or `none`).

**Q4. What is normal flow?**  
The default browser layout algorithm where block boxes stack vertically and inline content flows horizontally before floats, positioning, flex, or grid overrides apply.

**Q5. What is Flexbox?**  
A one-dimensional layout model for aligning and distributing items along a single row or column axis.

**Q6. What is CSS Grid?**  
A two-dimensional layout model that arranges items across simultaneous rows and columns.

**Q7. What is the difference between one-dimensional and two-dimensional layout?**  
One-dimensional layout (Flexbox) handles one axis at a time with wrapping, whereas two-dimensional layout (Grid) explicitly coordinates both rows and columns together.

**Q8. What is multi-column layout?**  
A layout mode that flows continuous text or content into newspaper-style vertical columns (`column-count`, `column-width`, `column-gap`).

## 9. Practice Problems

1. Create a container with three boxes.
2. Set different widths and heights.
3. Add padding and margin.
4. Change the `display` value of one element.
5. Create a two-column article using multi-column layout.

## Quick Revision

- CSS Layout controls how elements are arranged.
- Every element participates in a layout model.
- `display` controls an element's layout behavior.
- Normal flow is the default layout behavior.
- Flexbox and Grid are modern layout systems.
