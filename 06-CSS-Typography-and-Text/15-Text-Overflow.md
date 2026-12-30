# ✍️ 15. CSS Text Overflow

> **Summary:** `text-overflow` controls how clipped inline text is signaled (`clip` or `ellipsis`), typically paired with `white-space: nowrap`, `overflow: hidden`, and a constrained width for single-line truncation.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Code Example](#4-code-example)
- [5. Expected Output](#5-expected-output)
- [6. Real-Life Use Cases](#6-real-life-use-cases)
- [7. Common Mistakes](#7-common-mistakes)
- [8. Interview Questions](#8-interview-questions)
- [9. Practice Problems](#9-practice-problems)

---

## 1. English Explanation

The `text-overflow` property controls how hidden overflowing inline text is visually indicated. Common values:
- **`clip`** — cuts off overflowing text.
- **`ellipsis`** — displays an ellipsis (`...`) to indicate clipped text.

It generally requires text to remain on one line and overflow to be clipped.

## 2. সহজ বাংলা Explanation

- কোনো text container-এর width-এর বাইরে চলে গেলে সেটি কীভাবে দেখাবে, তা `text-overflow` নিয়ন্ত্রণ করে।
- `ellipsis` ব্যবহার করলে অতিরিক্ত text-এর জায়গায় `...` দেখা যায়।

## 3. Syntax

```css
selector {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

## 4. Code Example

### HTML
```html
<p class="title">
  This is a very long product title that cannot fit in one line
</p>
```

### CSS
```css
.title {
  width: 250px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

## 5. Expected Output

```text
This is a very long product...
```

The exact number of visible characters depends on the font and available width.

## 6. Real-Life Use Cases

- Product titles.
- Dashboard labels.
- Table cells.
- Compact cards.

## 7. Common Mistakes

- Using `ellipsis` without `overflow: hidden` or clipping.
- Forgetting `white-space: nowrap` for the common single-line pattern.
- Applying it without a constrained width.

## 8. Interview Questions

**Q1. What is `text-overflow`?**  
It controls how clipped overflowing inline text is indicated.

**Q2. What is `ellipsis`?**  
It visually indicates omitted overflowing text using an ellipsis.

**Q3. Does `text-overflow` alone clip text?**  
No. Overflow clipping and layout conditions are needed.

## 9. Practice Problems

1. Create a one-line `ellipsis` paragraph.
2. Apply `ellipsis` to a product title.
3. Create a `200px` wide text box with hidden overflow.
