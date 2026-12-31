# 🎨 16. CSS Box Shadow

> **Summary:** `box-shadow` renders one or more outer or `inset` shadows around an element's box—using horizontal/vertical offsets, blur, spread, and color to create depth and elevation.

## 📚 Table of Contents
- [1. What is Box Shadow?](#1-what-is-box-shadow)
- [2. Why Do We Use It?](#2-why-do-we-use-it)
- [3. Syntax](#3-syntax)
- [4. Basic Example](#4-basic-example)
- [5. Box Shadow Values](#5-box-shadow-values)
- [6. Negative Offset](#6-negative-offset)
- [7. Inset Shadow](#7-inset-shadow)
- [8. Multiple Shadows](#8-multiple-shadows)
- [9. সহজ বাংলা Explanation](#9-সহজ-বাংলা-explanation)
- [10. Real-world Use Cases](#10-real-world-use-cases)
- [11. Common Mistakes](#11-common-mistakes)
- [12. Interview Questions](#12-interview-questions)
- [13. Practice Problems](#13-practice-problems)

---

## 1. What is Box Shadow?

The `box-shadow` property adds shadow effects around an element's box.

## 2. Why Do We Use It?

- To create depth.
- To highlight cards.
- To improve UI appearance.
- To create floating effects.

## 3. Syntax

```css
selector {
    box-shadow: horizontal vertical blur spread color;
}
```

## 4. Basic Example

```css
.card {
    width: 250px;
    padding: 20px;
    background-color: white;

    box-shadow: 5px 5px 10px gray;
}
```

## 5. Box Shadow Values

| Value | Description |
| :--- | :--- |
| Horizontal offset | Moves shadow left or right. |
| Vertical offset | Moves shadow up or down. |
| Blur radius | Controls shadow softness. |
| Spread radius | Expands or shrinks shadow. |
| Color | Sets shadow color. |

## 6. Negative Offset

```css
.card {
    box-shadow: -5px -5px 10px gray;
}
```

## 7. Inset Shadow

```css
.box {
    box-shadow: inset 0 0 10px gray;
}
```

`inset` places the shadow inside the element.

## 8. Multiple Shadows

```css
.card {
    box-shadow:
        0 4px 8px rgba(0, 0, 0, 0.1),
        0 10px 20px rgba(0, 0, 0, 0.08);
}
```

## 9. সহজ বাংলা Explanation

`box-shadow` দিয়ে কোনো box-এর চারপাশে shadow তৈরি করা যায়।

- **Horizontal offset:** ডানে বা বামে সরায়।
- **Vertical offset:** উপরে বা নিচে সরায়।
- **Blur:** shadow কতটা ঝাপসা হবে।
- **Spread:** shadow-এর আকার বাড়ায় বা কমায়।

## 10. Real-world Use Cases

- Product cards.
- Login forms.
- Buttons.
- Dropdown menus.
- Floating components.

## 11. Common Mistakes

- Blur ও spread-এর কাজ গুলিয়ে ফেলা।
- অতিরিক্ত dark shadow ব্যবহার করা।
- Shadow দিয়ে গুরুত্বপূর্ণ focus indicator ঢেকে ফেলা।

## 12. Interview Questions

**Q1. What is `box-shadow`?**  
A CSS property that attaches one or more drop or inner shadows to an element's frame.

**Q2. What is the difference between blur and spread?**  
Blur radius softens and feathers the shadow edge, while spread radius grows (positive) or shrinks (negative) the shadow's shape before blurring.

**Q3. What does `inset` do?**  
It flips the shadow inside the element's border box (beneath the border, above the background).

**Q4. Can an element have multiple shadows?**  
Yes—separate shadow definitions with commas, with the first shadow drawn on top.

## 13. Practice Problems

1. Create a card with a soft shadow.
2. Create an inset shadow.
3. Apply two shadows to one element.
4. Create a button with a subtle shadow.
