# ✍️ 16. CSS Word Break and Overflow Wrap

> **Summary:** `word-break` and `overflow-wrap` control how long words, URLs, and unbreakable strings wrap inside constrained containers—`overflow-wrap: anywhere` is typically safer for long URLs than aggressive `word-break: break-all`.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Syntax](#3-syntax)
- [4. Word Break Values](#4-word-break-values)
- [5. Overflow Wrap Values](#5-overflow-wrap-values)
- [6. Code Example](#6-code-example)
- [7. Expected Output](#7-expected-output)
- [8. Real-Life Use Cases](#8-real-life-use-cases)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)

---

## 1. English Explanation

These CSS properties help control how long words and unbreakable text behave inside a container.

- **`word-break`**: Controls how words break when they reach the edge of a line.
- **`overflow-wrap`**: Allows a long word or unbreakable string to break onto another line when it would otherwise overflow.

## 2. সহজ বাংলা Explanation

- কোনো বড় word বা long URL container-এর বাইরে চলে গেলে কীভাবে line break হবে, তা এই properties নিয়ন্ত্রণ করে।
- `overflow-wrap` সাধারণত long word-এর overflow আটকানোর জন্য ভালো option।

## 3. Syntax

```css
selector {
  word-break: value;
  overflow-wrap: value;
}
```

## 4. Word Break Values

```css
.text {
  word-break: normal;
}

.text {
  word-break: break-all;
}

.text {
  word-break: keep-all;
}
```

- **`normal`**: Default word-breaking rule.
- **`break-all`**: প্রয়োজনে যেকোনো character-এর মধ্যে break করতে পারে।
- **`keep-all`**: CJK text-এর জন্য word-breaking behavior নিয়ন্ত্রণ করে; অন্য script-এ সাধারণত `normal`-এর মতো আচরণ করে।

## 5. Overflow Wrap Values

```css
.text {
  overflow-wrap: normal;
}

.text {
  overflow-wrap: anywhere;
}

.text {
  overflow-wrap: break-word;
}
```

- **`normal`**: Default breaking rules.
- **`anywhere`**: প্রয়োজন হলে long unbreakable text-এর যেকোনো জায়গায় break হতে পারে; এসব break `min-content` sizing-এও বিবেচিত হয়।
- **`break-word`**: প্রয়োজনে long word break করে, কিন্তু soft wrap opportunity `min-content` sizing-এ `anywhere`-এর মতো প্রভাব ফেলে না।

## 6. Code Example

### HTML
```html
<div class="message">
  [https://example.com/a/very/long/unbroken/url/that/might/overflow](https://example.com/a/very/long/unbroken/url/that/might/overflow)
</div>
```

### CSS
```css
.message {
  width: 250px;
  border: 1px solid gray;
  overflow-wrap: anywhere;
}
```

## 7. Expected Output

The long URL will break onto additional lines instead of overflowing horizontally.

## 8. Real-Life Use Cases

- Long URLs.
- Chat messages.
- User-generated text.
- Product descriptions.
- Responsive cards.

## 9. Common Mistakes

- Using `break-all` on normal paragraphs, making words look awkward.
- Forgetting to handle long user-generated text.
- Confusing `overflow-wrap` with `white-space`.

## 10. Interview Questions

**Q1. What does `word-break` do?**  
It controls where words can break across lines.

**Q2. What does `overflow-wrap` do?**  
It allows long unbreakable text to break when necessary to prevent overflow.

**Q3. Which is often better for long URLs?**  
`overflow-wrap: anywhere` is a useful choice for preventing overflow without aggressively breaking ordinary words.

## 11. Practice Problems

1. Make a long URL wrap inside a `250px` container.
2. Compare `word-break: break-all` and `overflow-wrap: anywhere`.
3. Create a chat message box that handles long text.
