# ↔️ 04. CSS Inline Elements

> **Summary:** Inline elements flow horizontally with surrounding text, wrap across lines, ignore explicit `width`/`height` (for non-replaced boxes), and only shift horizontal layout with margins—while vertical padding/borders can paint past line boxes.

## 📚 Table of Contents
- [1. What Are Inline Elements?](#1-what-are-inline-elements)
- [2. Characteristics](#2-characteristics)
- [3. Common Inline Elements](#3-common-inline-elements)
- [4. Width and Height](#4-width-and-height)
- [5. Margin and Padding](#5-margin-and-padding)
- [6. Display Inline](#6-display-inline)
- [7. Code Example](#7-code-example)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Are Inline Elements?

**English Explanation:**  
Inline-level elements participate in the inline formatting context and flow alongside text and other inline content.

**সহজ বাংলা Explanation:**  
Inline element সাধারণত text-এর মতো একই line-এ থাকে। প্রয়োজন হলে line-এর জায়গা শেষ হলে পরের line-এ চলে যায়।

**Example:**

```html
<p>
  Learn <strong>HTML</strong> and <em>CSS</em>.
</p>
```

## 2. Characteristics

- Does not normally start on a new line.
- Flows with surrounding text.
- Can wrap onto another line.
- Width and height do not normally control non-replaced inline boxes.
- Vertical padding and borders can paint outside the line box without increasing its line height in the same way as block boxes.

## 3. Common Inline Elements

| Element | Purpose |
| :--- | :--- |
| `<span>` | Generic inline container. |
| `<a>` | Link. |
| `<strong>` | Strong importance. |
| `<em>` | Emphasis. |
| `<b>` | Bring attention. |
| `<i>` | Alternate voice or mood. |
| `<small>` | Side comments or small print. |
| `<code>` | Code fragment. |
| `<label>` | Form control label. |

Some replaced elements, such as images and form controls, have different sizing behavior even though they can participate inline.

## 4. Width and Height

For a typical non-replaced inline element, setting `width` and `height` does not work like it does for a block box.

```css
span {
  width: 200px;
  height: 100px;
}
```

The `width` and `height` will not normally determine the size of a regular inline box. If you need explicit dimensions, consider `inline-block` or `block`.

## 5. Margin and Padding

Horizontal margin and padding work normally. Vertical margin does not affect the surrounding inline layout in the same way as block margins. Vertical padding and borders may visually extend beyond the line box.

## 6. Display Inline

```html
<div class="inline-box">First</div>
<div class="inline-box">Second</div>
```

```css
.inline-box {
  display: inline;
  background-color: lightgreen;
  padding: 10px;
}
```

Both elements now participate in inline flow.

## 7. Code Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Inline Elements</title>

  <style>
    .highlight {
      background-color: yellow;
      color: black;
    }
  </style>
</head>
<body>

  <h1>Inline Elements</h1>

  <p>
    I am learning
    <strong class="highlight">HTML</strong>
    and
    <em class="highlight">CSS</em>
    for web development.
  </p>

</body>
</html>
```

**Expected Output:**  
`HTML` and `CSS` will appear inside the paragraph's text flow, with highlighted backgrounds.

## 8. Common Mistakes

- Expecting normal inline elements to accept `width` and `height` like blocks.
- Assuming inline elements always stay on one line.
- Using `<span>` when a semantic element is more appropriate.
- Forgetting that inline content can wrap.
- Confusing `inline` display with `inline-block` display.

## 9. Interview Questions

**Q1. What is an inline element?**  
An element whose outer display places it inside an inline formatting context so it flows with text rather than starting a new block line.

**Q2. Give examples of inline elements.**  
`<span>`, `<a>`, `<strong>`, `<em>`, `<b>`, `<i>`, `<small>`, `<code>`, and `<label>`.

**Q3. Do normal inline elements accept `width` and `height`?**  
No—non-replaced inline boxes ignore `width` and `height` properties (unlike replaced elements such as `<img>`).

**Q4. Can inline elements wrap?**  
Yes—when a line runs out of horizontal space, inline content wraps naturally onto subsequent lines.

**Q5. What is the difference between `inline` and `block`?**  
Block elements start on a new line, fill available width, and accept full vertical/horizontal box sizing; inline elements stay within line flow and ignore vertical margin/width/height layout constraints.

**Q6. Can a block element be changed to inline?**  
Yes—setting `display: inline` makes it participate in inline flow, though HTML content-model rules still apply.

**Q7. What is the purpose of `<span>`?**  
A generic, non-semantic inline wrapper for styling or scripting small fragments of text without adding structural meaning.

## 10. Practice Problems

1. Create a paragraph with multiple inline elements.
2. Highlight selected words using `<span>`.
3. Apply background and padding.
4. Try setting `width` and `height` on a `<span>`.
5. Change the `<span>` to `inline-block` and compare.

## Quick Revision

- Inline content flows with text.
- It normally does not start on a new line.
- Normal inline boxes do not use `width` and `height` like block boxes.
- Inline content can wrap.
- Use semantic HTML elements whenever possible.
