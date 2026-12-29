# 📦 02. Content

> **Summary:** Content is the innermost layer of the CSS Box Model, holding text, media, or child elements; under `content-box`, `width` and `height` set only this area before padding and border add on.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Code Example](#4-code-example)
- [5. Expected Output](#5-expected-output)
- [6. Adding Padding and Border](#6-adding-padding-and-border)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

**Content** is the innermost part of the CSS Box Model. It contains the actual text, image, video, or child elements inside an HTML element.

The `width` and `height` properties usually define the content area's dimensions when `box-sizing: content-box` is used.

## 2. সহজ বাংলা Explanation

- **Content** হচ্ছে element-এর আসল অংশ, যেখানে text, image বা অন্য HTML element থাকে।
- `content-box` ব্যবহার করলে CSS-এর `width` ও `height` শুধু content area-এর size নির্ধারণ করে। Padding ও border এর সঙ্গে পরে যোগ হয়।

## 3. Syntax

```css
selector {
  width: value;
  height: value;
}
```

## 4. Code Example

### HTML
```html
<div class="content-box">
  Hello CSS
</div>
```

### CSS
```css
.content-box {
  width: 250px;
  height: 100px;
  background-color: lightblue;
}
```

## 5. Expected Output

A light-blue box:
- **Content width:** `250px`
- **Content height:** `100px`
- No padding or border specified

## 6. Adding Padding and Border

```css
.content-box {
  width: 250px;
  height: 100px;
  padding: 20px;
  border: 5px solid navy;
}
```

With `content-box`:
- **Total width:** `250 + 40 + 10 = 300px`
- **Total height:** `100 + 40 + 10 = 150px`

## 7. Real-Life Use Cases

- Defining the size of cards.
- Setting image dimensions.
- Controlling text container sizes.
- Creating fixed-size UI elements.

## 8. Common Mistakes

- Thinking `width` always includes padding and border.
- Setting a fixed height for long text without considering overflow.
- Forgetting that child content may affect layout if dimensions are not constrained.

## 9. Interview Questions

**Q1. What is content in the Box Model?**  
The innermost area that holds the actual element content.

**Q2. Does `width` include padding by default?**  
No. With `content-box`, `width` applies to the content area only.

## 10. Practice Problems

1. Create a box with `300px` width and `150px` height.
2. Add `20px` padding and calculate the new total size.
3. Add a `4px` border and recalculate.
