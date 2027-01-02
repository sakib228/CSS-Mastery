# 🔄 02. CSS Normal Flow

> **Summary:** Normal flow is the browser's default layout algorithm—stacking block-level boxes vertically and flowing inline content horizontally until overridden by `float`, `position`, Flexbox, or Grid.

## 📚 Table of Contents
- [1. What Is Normal Flow?](#1-what-is-normal-flow)
- [2. How Normal Flow Works](#2-how-normal-flow-works)
- [3. Block-Level Flow](#3-block-level-flow)
- [4. Inline-Level Flow](#4-inline-level-flow)
- [5. Normal Flow Example](#5-normal-flow-example)
- [6. What Changes Normal Flow?](#6-what-changes-normal-flow)
- [7. Common Mistakes](#7-common-mistakes)
- [8. Interview Questions](#8-interview-questions)
- [9. Practice Problems](#9-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Is Normal Flow?

**English Explanation:**  
Normal flow is the default way browsers arrange elements in a document when no layout technique changes their placement.

**সহজ বাংলা Explanation:**  
কোনো special layout system ব্যবহার না করলে browser যেভাবে HTML elements সাজায়, সেটাই Normal Flow।

**Example:**

```html
<h1>Hello</h1>
<p>Welcome to CSS.</p>
<div>Learning Layout</div>
```

এগুলো সাধারণত document order অনুযায়ী একটির পর একটি display হবে।

## 2. How Normal Flow Works

Normal flow মূলত দুই ধরনের layout behavior-এর মাধ্যমে content সাজায়:
1. Block-level layout.
2. Inline-level layout.

## 3. Block-Level Flow

Block-level boxes সাধারণত নতুন line থেকে শুরু হয়।

```html
<div>First Box</div>
<div>Second Box</div>
<div>Third Box</div>
```

```css
div {
  background-color: lightblue;
  margin-bottom: 10px;
  padding: 15px;
}
```

**Expected Output:**  
`First Box`, `Second Box`, এবং `Third Box`—প্রতিটি block box সাধারণত পরের line-এ vertically থাকবে।

## 4. Inline-Level Flow

Inline-level content text-এর মতো line-এর মধ্যে flow করে।

```html
<span>HTML</span>
<span>CSS</span>
<span>JavaScript</span>
```

```css
span {
  background-color: lightgreen;
}
```

**Expected Output:**  
`HTML CSS JavaScript` — যদি জায়গা কম হয়, inline content পরের line-এ wrap হতে পারে।

## 5. Normal Flow Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Normal Flow</title>

  <style>
    .box {
      background-color: lightblue;
      padding: 15px;
      margin-bottom: 10px;
    }

    .text {
      background-color: lightgreen;
    }
  </style>
</head>
<body>

  <h1>Normal Flow Example</h1>

  <div class="box">First Block</div>
  <div class="box">Second Block</div>

  <p>
    Learn
    <span class="text">HTML</span>
    and
    <span class="text">CSS</span>
  </p>

</body>
</html>
```

**Expected Output:**
- Heading appears first.
- Two block boxes appear vertically.
- Inline spans appear inside the paragraph's text flow.

## 6. What Changes Normal Flow?

Some CSS layout techniques change how elements participate in normal flow.

### Float

```css
img {
  float: left;
}
```

### Absolute Positioning

```css
.box {
  position: absolute;
  top: 20px;
  left: 30px;
}
```

An absolutely positioned element is removed from normal flow.

### Flexbox

```css
.container {
  display: flex;
}
```

### Grid

```css
.container {
  display: grid;
}
```

Flexbox and Grid establish their own layout contexts for their children.

## 7. Common Mistakes

- Thinking every element behaves like a block.
- Assuming inline elements always stay on one line.
- Forgetting that absolute positioning removes an element from normal flow.
- Confusing normal flow with Flexbox.
- Assuming float works exactly like normal block layout.

## 8. Interview Questions

**Q1. What is normal flow?**  
The default browser layout algorithm that positions elements according to document order and box type before overrides apply.

**Q2. What are block-level boxes?**  
Boxes that start on a new line and expand along the inline axis to fill available container width.

**Q3. What are inline-level boxes?**  
Boxes that flow horizontally within a line of text and wrap across lines when space runs out.

**Q4. How do block and inline content behave differently?**  
Block boxes stack vertically and accept full vertical/horizontal margins and sizing, whereas inline boxes stay within line flow and ignore vertical margin/width/height constraints.

**Q5. Which CSS properties can change normal flow?**  
`float`, `position` (`absolute`, `fixed`, `sticky`), `display` (`flex`, `grid`, `none`, `table`), and multi-column properties.

**Q6. Does absolute positioning remove an element from normal flow?**  
Yes—it is taken out of normal flow, so surrounding elements do not reserve space for it.

**Q7. Do Flexbox and Grid use normal flow for their children?**  
No—their direct children participate in flex or grid formatting contexts rather than normal flow (though contents *inside* each item still follow normal flow).

## 9. Practice Problems

1. Create three block elements.
2. Create three inline elements.
3. Observe how both behave.
4. Change an element from block to inline.
5. Apply `position: absolute` and observe the layout.
6. Compare normal flow with Flexbox.

## Quick Revision

- Normal flow is the default document layout.
- Block-level boxes generally stack vertically.
- Inline content flows within lines.
- Float and positioning can alter normal-flow behavior.
- Flexbox and Grid create different layout contexts.
