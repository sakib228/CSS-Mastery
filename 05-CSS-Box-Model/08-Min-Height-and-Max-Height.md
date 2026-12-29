# 📏 08. Min-Height and Max-Height

> **Summary:** `min-height` sets a floor so dynamic content can still expand, while `max-height` caps vertical growth and pairs with `overflow` to control clipping or scrolling.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Code Example](#4-code-example)
- [5. Expected Output](#5-expected-output)
- [6. Max Height Example](#6-max-height-example)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

- **`min-height`** sets the minimum height an element can have.
- **`max-height`** sets the maximum height an element can have.

They are useful when content size changes dynamically.

## 2. সহজ বাংলা Explanation

- **`min-height`** element-কে নির্দিষ্ট height-এর চেয়ে ছোট হতে দেয় না।
- **`max-height`** element-এর height একটি সীমার মধ্যে রাখে।
- Content বাড়লে height কীভাবে adjust হবে, সেটি বুঝতে `overflow`-ও গুরুত্বপূর্ণ।

## 3. Syntax

```css
.box {
  min-height: 200px;
  max-height: 500px;
}
```

## 4. Code Example

### HTML
```html
<div class="card">
  <h2>Product Card</h2>
  <p>This card has a minimum height.</p>
</div>
```

### CSS
```css
.card {
  min-height: 250px;
  padding: 20px;
  background-color: lightblue;
}
```

## 5. Expected Output

The card will be at least `250px` tall. If its content requires more space, its height can grow beyond `250px`.

## 6. Max Height Example

```css
.description {
  max-height: 150px;
  overflow: auto;
}
```

The content area is limited to `150px` high and excess content can be scrolled.

## 7. Real-Life Use Cases

- Product cards with consistent minimum size.
- Scrollable descriptions.
- Dashboard panels.
- Modal content areas.

## 8. Common Mistakes

- Using fixed `height` for dynamic content.
- Setting `max-height` without deciding how `overflow` should behave.
- Expecting `min-height` to prevent the element from growing.

## 9. Interview Questions

**Q1. What is `min-height`?**  
The minimum height an element can have.

**Q2. Can an element grow beyond `min-height`?**  
Yes, when its content needs more space.

**Q3. What can happen when content exceeds `max-height`?**  
It may overflow, be clipped, or become scrollable depending on the `overflow` property.

## 10. Practice Problems

1. Create a card with `min-height: 200px`.
2. Create a panel with `max-height: 300px` and scrolling.
3. Explain why `min-height` can be safer than fixed `height` for text cards.
