# 🚫 06. CSS Display None

> **Summary:** `display: none` prevents an element from generating a layout box—removing it from visual flow and reserving no space, while keeping the node in the DOM so CSS or JavaScript can restore it.

## 📚 Table of Contents
- [1. What Is Display None?](#1-what-is-display-none)
- [2. How It Works](#2-how-it-works)
- [3. Display None vs Visibility Hidden](#3-display-none-vs-visibility-hidden)
- [4. Practical Examples](#4-practical-examples)
- [5. Use Cases](#5-use-cases)
- [6. Common Mistakes](#6-common-mistakes)
- [7. Interview Questions](#7-interview-questions)
- [8. Practice Problems](#8-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Is Display None?

**English Explanation:**  
`display: none` prevents an element from generating a CSS box.

**সহজ বাংলা Explanation:**  
কোনো element-এ `display: none` দিলে সেটি webpage-এর layout থেকে সরিয়ে যায়। অর্থাৎ element দেখা যায় না এবং তার জন্য layout space-ও থাকে না।

## 2. How It Works

```css
.box {
  display: none;
}
```

The element:
- Is not visually displayed.
- Does not occupy layout space.
- Is normally removed from the accessibility tree.
- Does not participate in the layout.

## 3. Display None vs Visibility Hidden

| Feature | `display: none` | `visibility: hidden` |
| :--- | :--- | :--- |
| Visually hidden | Yes. | Yes. |
| Layout space preserved | No. | Yes. |
| Generates a layout box | No. | Yes. |
| Normally exposed to assistive technology | No. | No. |
| Can be shown again | Yes. | Yes. |

## 4. Practical Examples

### HTML

```html
<div class="box visible">Visible Box</div>
<div class="box hidden">Hidden Box</div>
<div class="box visible">Another Box</div>
```

### CSS

```css
.box {
  padding: 20px;
  margin-bottom: 10px;
  background-color: lightblue;
}

.hidden {
  display: none;
}
```

**Expected Output:**  
Only two boxes appear. The hidden box does not reserve space.

## 5. Use Cases

- Hide inactive interface sections.
- Hide menus until needed.
- Hide optional content.
- Control visibility through JavaScript.
- Remove elements from layout when not needed.

**Example:**

```html
<button id="toggleButton">Show Message</button>

<p id="message" style="display: none;">
  Welcome to CSS!
</p>

<script>
  const button = document.getElementById("toggleButton");
  const message = document.getElementById("message");

  button.addEventListener("click", () => {
    const isHidden = message.style.display === "none";

    message.style.display = isHidden ? "block" : "none";

    button.textContent = isHidden
      ? "Hide Message"
      : "Show Message";
  });
</script>
```

## 6. Common Mistakes

- Thinking `display: none` preserves layout space.
- Confusing it with `visibility: hidden`.
- Using it when an element should remain accessible.
- Forgetting that an element hidden with CSS may still exist in the DOM.
- Assuming `display` changes can be animated like `opacity`.

## 7. Interview Questions

**Q1. What is `display: none`?**  
A CSS display value that stops an element from generating layout boxes so it neither renders nor occupies space.

**Q2. Does it preserve layout space?**  
No—neighboring elements collapse into the space the element would have taken.

**Q3. What is the difference between `display: none` and `visibility: hidden`?**  
`display: none` removes the element's box from layout entirely, whereas `visibility: hidden` hides it visually while preserving its layout footprint.

**Q4. Does the element remain in the DOM?**  
Yes—it stays in the DOM tree and can still be queried or updated with JavaScript.

**Q5. Can JavaScript show a hidden element again?**  
Yes—by toggling a class or updating `display` back to an appropriate value such as `block`, `flex`, `grid`, or `inline-block`.

**Q6. Is `display: none` suitable for every type of hidden content?**  
No—if content should stay available to assistive technology (such as screen-reader-only text) or animate smoothly without discrete transitions, another pattern is needed.

## 8. Practice Problems

1. Create three boxes.
2. Hide the second box using `display: none`.
3. Observe the layout.
4. Create a show/hide button using JavaScript.
5. Compare it with `visibility: hidden`.

## Quick Revision

- `display: none` prevents the element from generating a box.
- It does not reserve layout space.
- The element remains in the DOM.
- JavaScript can change its `display` value.
- It differs from `visibility: hidden`.
