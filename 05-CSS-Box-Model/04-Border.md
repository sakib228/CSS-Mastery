# 📦 04. Border

> **Summary:** Border is the edge surrounding an element's content and padding; it requires a border style to render and adds to box dimensions under `content-box`.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Border Properties](#4-border-properties)
- [5. Individual Borders](#5-individual-borders)
- [6. Code Example](#6-code-example)
- [7. Expected Output](#7-expected-output)
- [8. Real-Life Use Cases](#8-real-life-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. English Explanation

A **border** is the edge surrounding an element's content and padding. It can have different widths, styles, and colors.

## 2. সহজ বাংলা Explanation

- **Border** হলো content ও padding-এর চারপাশের সীমানা। এটি element-এর edge তৈরি করে এবং size, style, color দিয়ে customize করা যায়।

## 3. Syntax

```css
.box {
  border: 2px solid black;
}
```

## 4. Border Properties

```css
.box {
  border-width: 3px;
  border-style: solid;
  border-color: blue;
}
```

Common border styles:
- `solid`
- `dashed`
- `dotted`
- `double`
- `none`

## 5. Individual Borders

```css
.box {
  border-top: 2px solid red;
  border-right: 3px dashed blue;
  border-bottom: 4px dotted green;
  border-left: 5px double black;
}
```

## 6. Code Example

### HTML
```html
<div class="card">
  CSS Border
</div>
```

### CSS
```css
.card {
  width: 200px;
  padding: 20px;
  border: 5px solid navy;
  background-color: lightyellow;
}
```

## 7. Expected Output

A light-yellow box with a `5px` navy border. With `content-box`, total width:

```text
200 + 40 + 10 = 250px
```

## 8. Real-Life Use Cases

- Card outlines.
- Input field borders.
- Button styling.
- Table cell boundaries.

## 9. Common Mistakes

- Setting `border-width` without a `border-style`.
- Forgetting `border` adds to size with `content-box`.
- Confusing `border` with `outline`.

## 10. Interview Questions

**Q1. What is a border?**  
The edge around content and padding.

**Q2. Does border affect element dimensions?**  
Yes, with `content-box`; with `border-box`, it is included in the declared width and height.

## 11. Practice Problems

1. Create a card with a `3px` `solid` border.
2. Use different border styles on all four sides.
3. Calculate the total width of a `200px` content box with `20px` padding and a `5px` border.
