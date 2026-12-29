# 📐 06. Width and Height

> **Summary:** `width` and `height` set an element's content dimensions under default `content-box`, while `auto` lets block elements adapt to available space and content height.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Code Example](#4-code-example)
- [5. Calculation](#5-calculation)
- [6. Auto Dimensions](#6-auto-dimensions)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `width` property sets the width of an element's content area by default. The `height` property sets its content area's height.

With `box-sizing: content-box`, padding and border are added outside the declared dimensions.

## 2. সহজ বাংলা Explanation

- `width` element-এর প্রস্থ এবং `height` element-এর উচ্চতা নির্ধারণ করে।
- Default `content-box` হলে `width` ও `height` শুধু content-এর জন্য। Padding এবং border পরে যোগ হয়।

## 3. Syntax

```css
.box {
  width: 300px;
  height: 150px;
}
```

## 4. Code Example

### HTML
```html
<div class="box">
  CSS Box
</div>
```

### CSS
```css
.box {
  width: 300px;
  height: 150px;
  padding: 20px;
  border: 5px solid black;
  background-color: lightblue;
}
```

## 5. Calculation

With `content-box`:
- **Total width:** `300 + 40 + 10 = 350px`
- **Total height:** `150 + 40 + 10 = 200px`

## 6. Auto Dimensions

```css
.box {
  width: auto;
  height: auto;
}
```

For many block elements, `width: auto` allows the element to fill available inline space. `height: auto` generally allows the height to grow according to its content.

## 7. Real-Life Use Cases

- Setting card dimensions.
- Image sizing.
- Creating containers.
- Designing buttons and input fields.

## 8. Common Mistakes

- Using fixed `height` for text that may grow.
- Forgetting `padding` and `border` in total dimensions.
- Assuming `width: 100%` means the element can never overflow.

## 9. Interview Questions

**Q1. What does `width` control by default?**  
The content area's width.

**Q2. What is the default `height`?**  
Usually `auto`, allowing the element to size based on its content and layout.

## 10. Practice Problems

1. Create a `400px` wide and `200px` high box.
2. Add `20px` padding and calculate its outer size.
3. Compare `height: auto` and `height: 200px`.
