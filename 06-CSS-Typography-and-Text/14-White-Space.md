# ✍️ 14. CSS White Space

> **Summary:** `white-space` controls how spaces, tabs, and line breaks are collapsed or preserved and whether text wraps onto new lines.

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

The `white-space` property controls how spaces, tabs, and line breaks inside text are handled, including whether text wraps onto new lines.

## 2. সহজ বাংলা Explanation

- HTML text-এর extra spaces, line break এবং text নতুন line-এ wrap হবে কি না, তা `white-space` নিয়ন্ত্রণ করে।

## 3. Syntax

```css
selector {
  white-space: value;
}
```

## 4. Common Values

| Value | Behavior |
| :--- | :--- |
| `normal` | Collapses whitespace and wraps text normally. |
| `nowrap` | Collapses whitespace but prevents wrapping. |
| `pre` | Preserves whitespace and line breaks; no wrapping. |
| `pre-wrap` | Preserves whitespace and line breaks; allows wrapping. |
| `pre-line` | Collapses spaces but preserves line breaks. |
| `break-spaces` | Preserves spaces and allows wrapping with special trailing-space behavior. |

## 5. Code Example

### HTML
```html
<p class="normal">
  Learn     CSS
  Typography
</p>

<p class="pre">
  Learn     CSS
  Typography
</p>
```

### CSS
```css
.normal {
  white-space: normal;
}

.pre {
  white-space: pre;
}
```

## 6. Expected Output

- Normal text collapses multiple spaces and wraps as needed.
- Preformatted text preserves spaces and line breaks from the HTML source.

## 7. Real-Life Use Cases

- Code snippets.
- Chat messages.
- Text labels.
- Preventing navigation text wrapping.

## 8. Common Mistakes

- Using `nowrap` on long text without handling overflow.
- Expecting `normal` whitespace to preserve multiple spaces.
- Using `pre` for responsive paragraphs without considering wrapping.

## 9. Interview Questions

**Q1. What is `white-space`?**  
It controls whitespace handling and text wrapping.

**Q2. What does `nowrap` do?**  
It prevents text from wrapping onto multiple lines.

**Q3. What is `pre-wrap`?**  
It preserves spaces and line breaks while allowing wrapping.

## 10. Practice Problems

1. Preserve spaces and line breaks in a code sample.
2. Prevent a navigation label from wrapping.
3. Compare `pre`, `pre-wrap`, and `normal`.
