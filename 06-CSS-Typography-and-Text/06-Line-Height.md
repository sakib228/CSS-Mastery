# ✍️ 06. CSS Line Height

> **Summary:** `line-height` controls the vertical height of a line box, and unitless values are preferred because they scale proportionally with `font-size` for clean readability.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Common Values](#4-common-values)
- [5. Code Example](#5-code-example)
- [6. Expected Output](#6-expected-output)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `line-height` property sets the height of a line box in text. It controls vertical spacing between lines and helps improve readability.

## 2. সহজ বাংলা Explanation

- `line-height` text-এর এক লাইনের vertical space নিয়ন্ত্রণ করে।
- Paragraph-এর line গুলোর মধ্যে যথেষ্ট space থাকলে text পড়তে সহজ হয়।

## 3. Syntax

```css
selector {
  line-height: value;
}
```

## 4. Common Values

```css
p {
  line-height: 1.6;
}

h1 {
  line-height: 1.2;
}

.small-text {
  line-height: 24px;
}
```

Unitless values are generally recommended for body text because they scale with the element's `font-size`.

## 5. Code Example

### HTML
```html
<p class="text">
  CSS typography improves the readability of a website.
  Proper line spacing makes long paragraphs easier to read.
</p>
```

### CSS
```css
.text {
  font-size: 18px;
  line-height: 1.6;
}
```

## 6. Expected Output

The paragraph has more vertical spacing between its lines. For `18px` text:

```text
18 × 1.6 = 28.8px line-height
```

## 7. Real-Life Use Cases

- Blog articles.
- Documentation.
- Paragraph readability.
- Headings and buttons.

## 8. Common Mistakes

- Setting `line-height` too small.
- Using very large `line-height` for short headings.
- Using fixed pixel `line-height` everywhere.

## 9. Interview Questions

**Q1. What is `line-height`?**  
It sets the height of a line box and controls vertical spacing in text.

**Q2. Why use unitless `line-height`?**  
It scales proportionally with `font-size` and is easier to maintain.

**Q3. What is a common body text `line-height`?**  
Around `1.5` to `1.7` is a useful starting point, but design and font matter.

## 10. Practice Problems

1. Set paragraph `line-height` to `1.6`.
2. Create a heading with `line-height: 1.2`.
3. Compare `line-height` `1` and `2`.
