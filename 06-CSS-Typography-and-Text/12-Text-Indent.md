# ✍️ 12. CSS Text Indent

> **Summary:** `text-indent` offsets the first line of a block container inward (positive values) or outward (negative values for hanging indents) without shifting subsequent lines.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Code Example](#4-code-example)
- [5. Expected Output](#5-expected-output)
- [6. Negative Indent](#6-negative-indent)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `text-indent` property specifies how much the first line of a block of text is indented.

## 2. সহজ বাংলা Explanation

- `text-indent` paragraph-এর প্রথম line কতটুকু ভেতর থেকে শুরু হবে তা নির্ধারণ করে।

## 3. Syntax

```css
selector {
  text-indent: value;
}
```

## 4. Code Example

### HTML
```html
<p class="article">
  CSS is used to style HTML documents.
  It controls colors, spacing, layout, and typography.
</p>
```

### CSS
```css
.article {
  text-indent: 40px;
}
```

## 5. Expected Output

The first line starts `40px` farther inward. The remaining lines start at the normal position.

## 6. Negative Indent

```css
.article {
  text-indent: -20px;
}
```

Negative indentation can move the first line outward and is sometimes used in hanging-indent designs.

## 7. Real-Life Use Cases

- Article paragraphs.
- Traditional document layouts.
- Hanging indents.
- Editorial design.

## 8. Common Mistakes

- Expecting every line to be indented.
- Confusing `text-indent` with `padding-left`.
- Using negative indentation without controlling layout.

## 9. Interview Questions

**Q1. What does `text-indent` do?**  
It indents the first line of a block of text.

**Q2. Does it indent every line?**  
No, it normally affects the first formatted line.

## 10. Practice Problems

1. Indent the first line of a paragraph by `30px`.
2. Create a negative `text-indent` example.
3. Compare `text-indent` and `padding-left`.
