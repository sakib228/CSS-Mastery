# ✍️ 05. CSS Font Variant

> **Summary:** `font-variant` applies typographic variations such as `small-caps`, while granular properties like `font-variant-caps` offer finer control depending on font glyph support.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Code Example](#4-code-example)
- [5. Modern Property](#5-modern-property)
- [6. Expected Output](#6-expected-output)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

The `font-variant` property controls special typographic variations in a font. A common value is `small-caps`, which displays lowercase letters as smaller capital letters. Modern CSS also provides more detailed properties such as `font-variant-caps`.

## 2. সহজ বাংলা Explanation

- `font-variant` দিয়ে font-এর বিশেষ typography style ব্যবহার করা যায়।
- `small-caps` ব্যবহার করলে lowercase letter ছোট capital letter-এর মতো দেখায়।

## 3. Syntax

```css
selector {
  font-variant: value;
}
```

## 4. Code Example

### HTML
```html
<p class="small-caps">
  css typography mastery
</p>
```

### CSS
```css
.small-caps {
  font-variant: small-caps;
}
```

## 5. Modern Property

```css
.heading {
  font-variant-caps: small-caps;
}
```

## 6. Expected Output

Text will appear with small capital-style letters, depending on font support.

## 7. Real-Life Use Cases

- Editorial typography.
- Short headings.
- Decorative text treatments.
- Traditional document styling.

## 8. Common Mistakes

- Expecting `small-caps` to change text content.
- Using it for long body paragraphs.
- Assuming all fonts provide designed small-cap glyphs.

## 9. Interview Questions

**Q1. What is `font-variant`?**  
It applies special typographic variations to text.

**Q2. What does `small-caps` do?**  
It renders lowercase letters in a small-cap style.

## 10. Practice Problems

1. Create a paragraph using `small-caps`.
2. Compare normal text and `small-caps`.
3. Apply `small-caps` to a short heading.
