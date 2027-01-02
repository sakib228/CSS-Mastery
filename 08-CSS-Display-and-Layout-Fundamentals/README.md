# 📐 Phase 07 — CSS Display and Layout Fundamentals

<p align="center">
  <img src="https://img.shields.io/badge/CSS-Display%20%26%20Layout-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS Display and Layout">
  <img src="https://img.shields.io/badge/Level-Intermediate-orange?style=for-the-badge" alt="Intermediate Level">
  <img src="https://img.shields.io/badge/Status-Learning-blue?style=for-the-badge" alt="Learning">
</p>

<p align="center">
  <b>Learn how CSS controls element display, document flow, and layout behavior.</b>
</p>

---

## 📖 About This Phase

CSS Display and Layout Fundamentals explain how HTML elements occupy space, interact with surrounding elements, and control the arrangement of content on a webpage.

In this phase, I will learn how different `display` values work, how normal document flow behaves, and how CSS properties such as `float`, `clear`, and `overflow` affect layouts.

This phase builds the foundation for more advanced layout techniques such as Flexbox and CSS Grid.

## 🎯 Learning Objectives

After completing this phase, I will be able to:

- Understand CSS layout fundamentals.
- Explain normal document flow.
- Differentiate block, inline, and inline-block elements.
- Control element visibility.
- Understand `display: none` and `visibility`.
- Use float and clear properties.
- Manage overflowing content.
- Create multi-column layouts.
- Understand column count and column gap.
- Build practical layouts using CSS.

---

## 📚 Table of Contents

| No. | Topic | Notes |
| --- | --- | --- |
| 01 | What is CSS Layout? | [Read](./01-What-is-CSS-Layout.md) |
| 02 | Normal Flow | [Read](./02-Normal-Flow.md) |
| 03 | Block Elements | [Read](./03-Block-Elements.md) |
| 04 | Inline Elements | [Read](./04-Inline-Elements.md) |
| 05 | Inline-Block | [Read](./05-Inline-Block.md) |
| 06 | Display None | [Read](./06-Display-None.md) |
| 07 | Visibility | [Read](./07-Visibility.md) |
| 08 | Float | [Read](./08-Float.md) |
| 09 | Clear | [Read](./09-Clear.md) |
| 10 | Overflow Layout | [Read](./10-Overflow-Layout.md) |
| 11 | Multi-Column Layout | [Read](./11-Multi-Column-Layout.md) |
| 12 | Column Count and Gap | [Read](./12-Column-Count-and-Gap.md) |
| 13 | Layout Practice | [Practice](./13-Layout-Practice.md) |

---

## 🧠 Core CSS Layout Concepts

### 1. Display Property

The `display` property determines how an element participates in layout.

Common values:

```css
display: block;
display: inline;
display: inline-block;
display: none;
display: flex;
display: grid;
```

### 2. Normal Flow

Normal flow is the default way browsers arrange elements before other layout techniques change their behavior.

### 3. Block Elements

Block-level elements generally start on a new line and occupy the available inline space of their containing block.

### 4. Inline Elements

Inline elements participate in the text flow and do not normally start on a new line.

### 5. Inline-Block

Inline-block elements flow alongside inline content but can have explicit width and height.

### 6. Visibility

Visibility controls whether an element is visually displayed while generally preserving its layout space.

### 7. Float and Clear

`float` allows content to flow around an element.

`clear` prevents an element from being positioned alongside specified floated elements.

### 8. Overflow

The `overflow` property controls what happens when content exceeds an element's box.

### 9. Multi-Column Layout

CSS Multi-column Layout allows content to flow across multiple columns.

---

## 💻 Practical Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CSS Display and Layout</title>

  <style>
    .block {
      display: block;
      background: lightblue;
      padding: 15px;
      margin-bottom: 10px;
    }

    .inline {
      display: inline;
      background: lightgreen;
      padding: 5px;
    }

    .inline-block {
      display: inline-block;
      width: 120px;
      height: 60px;
      background: lightcoral;
      padding: 10px;
      margin: 10px;
    }
  </style>
</head>
<body>

  <h1>CSS Display Examples</h1>

  <div class="block">Block Element</div>

  <span class="inline">Inline Element</span>
  <span class="inline">Another Inline Element</span>

  <div class="inline-block">Inline Block</div>
  <div class="inline-block">Inline Block</div>

</body>
</html>
```

### Expected Output

- Block element appears on a separate line.
- Inline elements appear next to each other.
- Inline-block elements appear side by side while accepting width and height.

---

## 🛠️ Important Properties

| Property | Purpose |
| --- | --- |
| `display` | Defines an element's display behavior |
| `visibility` | Controls whether an element is visually visible |
| `float` | Allows content to flow around an element |
| `clear` | Controls positioning next to floated elements |
| `overflow` | Controls overflowing content |
| `column-count` | Specifies the number of columns |
| `column-gap` | Controls the space between columns |
| `column-width` | Suggests an ideal column width |
| `column-rule` | Adds a line between columns |

---

## ⚠️ Common Mistakes

- Confusing `display: none` with `visibility: hidden`.
- Assuming inline elements accept width and height normally.
- Using float for every modern page layout.
- Forgetting to clear floated content when necessary.
- Ignoring overflowing content.
- Using fixed dimensions without considering responsive layouts.
- Confusing multi-column layout with CSS Grid.
- Forgetting that `overflow: hidden` can clip content.

---

## 🎯 Practice Tasks

1. Create three block elements.
2. Convert block elements into inline elements.
3. Compare inline and inline-block.
4. Hide an element using `display: none`.
5. Hide an element using `visibility: hidden`.
6. Create a floated image with surrounding text.
7. Use `clear` to prevent text from wrapping beside a float.
8. Create a box with overflowing content.
9. Experiment with `overflow: auto` and `overflow: scroll`.
10. Create a two-column article layout.
11. Change the column count to three.
12. Add a gap between columns.

---

## 🎤 Interview Questions

1. What is CSS layout?
2. What is the display property?
3. What is normal flow?
4. What is the difference between block and inline elements?
5. What is the difference between inline and inline-block?
6. What is the difference between `display: none` and `visibility: hidden`?
7. What is the float property?
8. What does the clear property do?
9. What is overflow?
10. What is CSS Multi-column Layout?
11. What is the difference between `column-count` and `column-width`?
12. What is the difference between CSS Multi-column Layout and CSS Grid?

---

## 📌 Recommended Learning Resources

- [MDN — CSS display](https://developer.mozilla.org/en-US/docs/Web/CSS/display)
- [MDN — Normal Flow](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_display/Flow_layout)
- [MDN — CSS Float](https://developer.mozilla.org/en-US/docs/Web/CSS/float)
- [MDN — CSS Clear](https://developer.mozilla.org/en-US/docs/Web/CSS/clear)
- [MDN — CSS Overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)
- [MDN — CSS Multi-column Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_multicol_layout)

---

## ✅ Completion Checklist

- [ ] Understand CSS layout fundamentals.
- [ ] Understand normal flow.
- [ ] Understand block elements.
- [ ] Understand inline elements.
- [ ] Understand inline-block.
- [ ] Understand display none.
- [ ] Understand visibility.
- [ ] Understand float.
- [ ] Understand clear.
- [ ] Understand overflow.
- [ ] Understand multi-column layout.
- [ ] Understand column count and gap.
- [ ] Complete all layout practice tasks.
- [ ] Review interview questions.

---

## 🏆 Final Learning Outcome

After completing this phase, I should understand how CSS controls the display and positioning behavior of elements within normal document flow and how to build basic layouts using different CSS layout properties.

<p align="center">
  <b>Learn the Layout. Understand the Flow. Build Better Interfaces.</b>
</p>
