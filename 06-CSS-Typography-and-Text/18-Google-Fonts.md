# ✍️ 18. Google Fonts

> **Summary:** Google Fonts provides hosted web fonts via HTML `<link>` (generally preferred for earlier resource discovery) or CSS `@import`, letting you request only the weights you need alongside a fallback stack.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Using Google Fonts with HTML](#3-using-google-fonts-with-html)
- [4. Apply the Font](#4-apply-the-font)
- [5. Using @import](#5-using-import)
- [6. Expected Output](#6-expected-output)
- [7. Real-Life Use Cases](#7-real-life-use-cases)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)

---

## 1. English Explanation

Google Fonts is a font library that allows developers to use a variety of web fonts in their projects. Fonts can be loaded through a stylesheet link in HTML or imported in CSS.

- Official website: [https://fonts.google.com/](https://fonts.google.com/)

## 2. সহজ বাংলা Explanation

- Google Fonts হলো online font library, যেখান থেকে বিভিন্ন font website-এ ব্যবহার করা যায়।
- HTML-এর `<link>` অথবা CSS-এর `@import` দিয়ে font load করা যায়।

## 3. Using Google Fonts with HTML

Example using the **Inter** font:

```html
<head>
  <link rel="preconnect" href="[https://fonts.googleapis.com](https://fonts.googleapis.com)">
  <link rel="preconnect" href="[https://fonts.gstatic.com](https://fonts.gstatic.com)" crossorigin>
  <link href="[https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap](https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap)" rel="stylesheet">
</head>
```

## 4. Apply the Font

```css
body {
  font-family: "Inter", sans-serif;
}

h1 {
  font-weight: 700;
}
```

## 5. Using @import

```css
@import url("[https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap](https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap)");

body {
  font-family: "Inter", sans-serif;
}
```

For many production projects, HTML `<link>` is generally preferred over CSS `@import` because it can allow earlier discovery of the stylesheet resource.

## 6. Expected Output

The browser loads `Inter` and displays body text and headings using the requested font weights, if available.

## 7. Real-Life Use Cases

- Portfolio websites.
- Blog typography.
- Dashboard design.
- Landing page headings.
- Consistent branding.

## 8. Common Mistakes

- Using a font weight that was not requested.
- Forgetting the fallback font.
- Loading too many font families.
- Ignoring performance and privacy considerations when using a third-party font service.

## 9. Interview Questions

**Q1. What is Google Fonts?**  
A library of fonts that can be used in web projects.

**Q2. How can Google Fonts be added to HTML?**  
Using a stylesheet `<link>` in the document `<head>`.

**Q3. Why specify font weights in the font URL?**  
To request only the weights needed by the design.

## 10. Practice Problems

1. Add `Inter` to a webpage using an HTML `<link>`.
2. Use `400` and `700` font weights.
3. Create a heading using `Inter` and a `sans-serif` fallback.
