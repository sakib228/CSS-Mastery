# 📦 11. Overflow

> **Summary:** The `overflow` property controls how content behaves when it exceeds an element's box dimensions—whether it stays visible, clips, or triggers scrollbars.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Overflow Values](#4-overflow-values)
- [5. Code Example](#5-code-example)
- [6. Expected Output](#6-expected-output)
- [7. Overflow in One Direction](#7-overflow-in-one-direction)
- [8. Real-Life Use Cases](#8-real-life-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. English Explanation

The `overflow` property controls what happens when content is larger than an element's available box area.

## 2. সহজ বাংলা Explanation

কোনো element-এর নির্দিষ্ট জায়গার চেয়ে content বেশি হলে অতিরিক্ত content কীভাবে দেখাবে বা handle করবে, তা `overflow` নির্ধারণ করে।

## 3. Syntax

```css
.box {
  overflow: value;
}
```

## 4. Overflow Values

| Value | Behavior |
| :--- | :--- |
| `visible` | Content can overflow and remain visible. |
| `hidden` | Excess content is clipped. |
| `scroll` | Scrollbars are provided. |
| `auto` | Scrollbars appear when needed. |
| `clip` | Content is clipped without scrolling. |

## 5. Code Example

### HTML
```html
<div class="box">
  This is a long paragraph that may not fit inside the box.
  This extra text demonstrates how overflow works.
</div>
```

### CSS
```css
.box {
  width: 250px;
  height: 100px;
  border: 2px solid black;
  overflow: auto;
}
```

## 6. Expected Output

The box has fixed dimensions. If the text exceeds the available area, a scrollbar appears as needed.

## 7. Overflow in One Direction

```css
.box {
  overflow-x: auto;
  overflow-y: hidden;
}
```

- `overflow-x` controls horizontal overflow.
- `overflow-y` controls vertical overflow.

## 8. Real-Life Use Cases

- Scrollable cards.
- Code blocks.
- Dropdown menus.
- Image containers.
- Chat message areas.

## 9. Common Mistakes

- Using `overflow: hidden` and accidentally clipping important content.
- Setting fixed height for text without providing scrolling.
- Expecting `overflow: auto` to always show scrollbars.

## 10. Interview Questions

**Q1. What is `overflow`?**  
A property that controls content extending beyond an element's box.

**Q2. Difference between `hidden` and `auto`?**  
`hidden` clips excess content; `auto` provides scrolling when needed.

**Q3. What is `overflow-x`?**  
It controls horizontal overflow behavior.

## 11. Practice Problems

1. Create a scrollable text box.
2. Hide overflowing content inside a card.
3. Create a horizontal scrolling image gallery.
