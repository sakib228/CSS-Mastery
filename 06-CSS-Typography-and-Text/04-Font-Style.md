# ✍️ 04. CSS Font Style

> **Summary:** `font-style` sets whether text renders upright (`normal`), uses a dedicated italic typeface (`italic`), or slants (`oblique`).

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

The `font-style` property controls whether text appears `normal`, `italic`, or `oblique`.

## 2. সহজ বাংলা Explanation

- `font-style` দিয়ে text normal থাকবে নাকি `italic` বা `oblique` হবে তা নির্ধারণ করা হয়।

## 3. Syntax

```css
selector {
  font-style: value;
}
```

## 4. Common Values

```css
.normal {
  font-style: normal;
}

.italic {
  font-style: italic;
}

.oblique {
  font-style: oblique;
}
```

## 5. Code Example

### HTML
```html
<p class="normal">Normal text</p>
<p class="italic">Italic text</p>
<p class="oblique">Oblique text</p>
```

### CSS
```css
.italic {
  font-style: italic;
}

.oblique {
  font-style: oblique;
}
```

## 6. Expected Output

- Normal text appears upright.
- Italic text uses an italic font style when available.
- Oblique text appears slanted.

## 7. Real-Life Use Cases

- Quotes.
- Book titles.
- Emphasized phrases.
- Editorial content.

## 8. Common Mistakes

- Using `italic` for long paragraphs, reducing readability.
- Confusing `font-style` with `font-weight`.
- Applying `italic` everywhere.

## 9. Interview Questions

**Q1. What does `font-style` do?**  
It controls `normal`, `italic`, or `oblique` text styling.

**Q2. Difference between `italic` and `oblique`?**  
`italic` generally uses a specially designed italic typeface; `oblique` is a slanted style and may be synthesized by the browser.

## 10. Practice Problems

1. Make a quote italic.
2. Reset an italic element to `normal`.
3. Create three examples using `normal`, `italic`, and `oblique`.
