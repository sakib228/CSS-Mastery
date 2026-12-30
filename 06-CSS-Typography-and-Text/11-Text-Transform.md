# ✍️ 11. CSS Text Transform

> **Summary:** `text-transform` alters the visual casing of text (`uppercase`, `lowercase`, `capitalize`, `none`) for presentation without modifying the underlying HTML content.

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

The `text-transform` property changes the visual capitalization of text without changing the original text content.

## 2. সহজ বাংলা Explanation

- `text-transform` text-কে uppercase, lowercase অথবা capitalized style-এ দেখায়।
- এটি HTML-এর original text পরিবর্তন করে না, শুধু display style পরিবর্তন করে।

## 3. Syntax

```css
selector {
  text-transform: value;
}
```

## 4. Common Values

```css
.uppercase {
  text-transform: uppercase;
}

.lowercase {
  text-transform: lowercase;
}

.capitalize {
  text-transform: capitalize;
}

.normal {
  text-transform: none;
}
```

## 5. Code Example

### HTML
```html
<p class="uppercase">hello css</p>
<p class="lowercase">HELLO CSS</p>
<p class="capitalize">learn css typography</p>
```

### CSS
```css
.uppercase {
  text-transform: uppercase;
}

.lowercase {
  text-transform: lowercase;
}

.capitalize {
  text-transform: capitalize;
}
```

## 6. Expected Output

```text
HELLO CSS
hello css
Learn Css Typography
```

> **Note:** `capitalize` capitalizes the beginning of words based on CSS text transformation rules. It is not a reliable way to correct proper names or sentence grammar.

## 7. Real-Life Use Cases

- Navigation labels.
- Category badges.
- Button labels.
- Short headings.

## 8. Common Mistakes

- Assuming CSS changes the actual HTML text.
- Using `uppercase` for long paragraphs.
- Using `capitalize` as a replacement for correct text content.

## 9. Interview Questions

**Q1. What is `text-transform`?**  
It controls visual capitalization of text.

**Q2. Does `text-transform` change the HTML text itself?**  
No.

## 10. Practice Problems

1. Convert a heading to `uppercase`.
2. Make a paragraph `lowercase`.
3. Create uppercase navigation links.
