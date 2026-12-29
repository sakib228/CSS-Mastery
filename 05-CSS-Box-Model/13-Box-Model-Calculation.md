# 📦 13. Box Model Calculation

> **Summary:** Box Model calculation determines an element's rendered dimensions from `width`, `height`, `padding`, `border`, and `margin` based on `content-box` or `border-box`.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Content-Box Formula](#3-content-box-formula)
- [4. Example 1 — Content Box](#4-example-1--content-box)
- [5. Example 2 — Border Box](#5-example-2--border-box)
- [6. Quick Comparison](#6-quick-comparison)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

**Box Model calculation** helps determine an element's actual rendered dimensions by combining content, padding, border, and margin. The result depends on the `box-sizing` property.

## 2. সহজ বাংলা Explanation

- CSS-এ `width` ও `height` দিলেই element-এর পুরো size জানা যায় না।
- Padding, border এবং margin-ও হিসাব করতে হয়। `box-sizing` অনুযায়ী calculation আলাদা হয়।

## 3. Content-Box Formula

```text
Total Width =
Content Width + Left Padding + Right Padding
             + Left Border + Right Border

Total Height =
Content Height + Top Padding + Bottom Padding
              + Top Border + Bottom Border
```

Margin যোগ করলে element-এর চারপাশে মোট occupied space হিসাব করা যায়।

## 4. Example 1 — Content Box

```css
.box {
  width: 300px;
  height: 150px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
  box-sizing: content-box;
}
```

### Width Calculation
- **Content Width:** `300px`
- **Left Padding:** `20px`
- **Right Padding:** `20px`
- **Left Border:** `5px`
- **Right Border:** `5px`

```text
Total Element Width
= 300 + 20 + 20 + 5 + 5
= 350px
```

### Height Calculation
- **Content Height:** `150px`
- **Top Padding:** `20px`
- **Bottom Padding:** `20px`
- **Top Border:** `5px`
- **Bottom Border:** `5px`

```text
Total Element Height
= 150 + 20 + 20 + 5 + 5
= 200px
```

### Including Margin
- **Horizontal Space:** `350 + 10 + 10 = 370px`
- **Vertical Space:** `200 + 10 + 10 = 220px`

## 5. Example 2 — Border Box

```css
.box {
  width: 300px;
  height: 150px;
  padding: 20px;
  border: 5px solid black;
  box-sizing: border-box;
}
```

### Calculation
- **Total Width:** `300px`
- **Content Width:** `300 - 40 - 10 = 250px`

- **Total Height:** `150px`
- **Content Height:** `150 - 40 - 10 = 100px`

The declared `width` and `height` already include padding and border.

## 6. Quick Comparison

| Property | Content Box | Border Box |
| :--- | :--- | :--- |
| Declared width | Content only | Content + padding + border |
| Padding added outside? | Yes | No |
| Border added outside? | Yes | No |
| Easy layout sizing? | Requires extra calculation | Usually easier |

## 7. Real-Life Use Cases

- Calculating card widths.
- Debugging horizontal overflow.
- Building responsive layouts.
- Understanding browser DevTools box diagrams.

## 8. Common Mistakes

- Forgetting to count both left and right padding.
- Forgetting border thickness.
- Including margin in the element's own width.
- Using the `content-box` formula for `border-box` elements.

## 9. Interview Questions

**Q1. How do you calculate total width in `content-box`?**  
Add content width, horizontal padding, and horizontal border widths.

**Q2. Does margin belong to the element's `border-box` dimensions?**  
No. Margin is outside the border box.

**Q3. If `border-box` width is `400px` with `20px` padding and `5px` border on each side, what is content width?**  
`400 - 40 - 10 = 350px`.

## 10. Practice Problems

1. Width `250px`, padding `15px`, border `3px`: calculate total `content-box` width.
2. Width `400px` with `border-box`, padding `30px`, border `4px`: calculate content width.
3. Height `180px`, padding `10px`, border `2px`: calculate total `content-box` height.
4. A card's total width is `320px`, with `20px` padding and `5px` border on each side. Find its content width using `border-box`.
