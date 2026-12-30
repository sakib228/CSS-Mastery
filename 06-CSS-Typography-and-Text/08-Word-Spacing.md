# ✍️ 08. CSS Word Spacing

> **Summary:** `word-spacing` controls the horizontal gap between words in text—positive values widen gaps, while negative values pull words closer together.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Code Example](#4-code-example)
- [5. Expected Output](#5-expected-output)
- [6. Negative Word Spacing](#6-negative-word-spacing)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `word-spacing` property controls the spacing between words in text.

## 2. সহজ বাংলা Explanation

- `word-spacing` দিয়ে এক word থেকে আরেক word-এর দূরত্ব নিয়ন্ত্রণ করা হয়।

## 3. Syntax

```css
selector {
  word-spacing: value;
}
```

## 4. Code Example

### HTML
```html
<p class="spaced">
  Learn CSS Typography
</p>
```

### CSS
```css
.spaced {
  word-spacing: 10px;
}
```

## 5. Expected Output

The spaces between words will become larger.

## 6. Negative Word Spacing

```css
p {
  word-spacing: -2px;
}
```

This reduces word spacing, but excessive negative values may make text hard to read.

## 7. Real-Life Use Cases

- Decorative headings.
- Special text layouts.
- Adjusting typography in small labels.

## 8. Common Mistakes

- Confusing `word-spacing` with `letter-spacing`.
- Increasing spacing too much.
- Making paragraph readability worse.

## 9. Interview Questions

**Q1. What is `word-spacing`?**  
It controls the spacing between words.

**Q2. Difference between `letter-spacing` and `word-spacing`?**  
`letter-spacing` affects character spacing; `word-spacing` affects spaces between words.

## 10. Practice Problems

1. Set `word-spacing` to `8px`.
2. Compare `word-spacing` and `letter-spacing`.
3. Make a heading with `5px` `word-spacing`.
