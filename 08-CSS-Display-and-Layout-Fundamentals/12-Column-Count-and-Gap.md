# 📏 12. CSS Column Count and Gap

> **Summary:** Fine-tune multi-column flow with `column-count` (desired column count), `column-gap` (spacing between columns), `column-width` (ideal column width), the `columns` shorthand, and `column-rule` (divider line).

## 📚 Table of Contents
- [1. What Is Column Count?](#1-what-is-column-count)
- [2. Column Count Syntax](#2-column-count-syntax)
- [3. What Is Column Gap?](#3-what-is-column-gap)
- [4. Column Gap Syntax](#4-column-gap-syntax)
- [5. Column Width](#5-column-width)
- [6. Columns Shorthand](#6-columns-shorthand)
- [7. Column Rule](#7-column-rule)
- [8. Complete Example](#8-complete-example)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Is Column Count?

**English Explanation:**  
The `column-count` property specifies the desired number of columns in a multi-column container.

**সহজ বাংলা Explanation:**  
`column-count` দিয়ে content কতটি column-এ ভাগ হবে তা নির্ধারণ করা হয়।

## 2. Column Count Syntax

```css
.container {
  column-count: 3;
}
```

Example values:

```css
column-count: 1;
column-count: 2;
column-count: 3;
column-count: 4;
column-count: auto;
```

`auto` means the browser determines the column count based on the other multi-column settings and available space.

## 3. What Is Column Gap?

**English Explanation:**  
The `column-gap` property defines the space between columns.

**সহজ বাংলা Explanation:**  
একটি column এবং অন্য column-এর মাঝখানে কতটুকু gap থাকবে তা `column-gap` দিয়ে control করা হয়।

## 4. Column Gap Syntax

```css
.container {
  column-count: 3;
  column-gap: 30px;
}
```

Other examples:

```css
column-gap: 10px;
column-gap: 20px;
column-gap: 2rem;
column-gap: normal;
```

## 5. Column Width

`column-width` suggests an ideal width for each column.

```css
.article {
  column-width: 250px;
}
```

The browser determines how many columns can fit.

## 6. Columns Shorthand

The `columns` property is shorthand for `column-width` and `column-count`.

```css
.article {
  columns: 3 250px;
}
```

It is a flexible way to specify a preferred count and width.

## 7. Column Rule

`column-rule` creates a line between columns.

```css
.article {
  column-count: 3;
  column-gap: 30px;
  column-rule: 1px solid gray;
}
```

The rule is drawn in the gap between columns.

## 8. Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Column Count and Gap</title>

  <style>
    .article {
      column-count: 3;
      column-gap: 30px;
      column-rule: 2px solid #ddd;
      padding: 20px;
      background-color: #f8f8f8;
    }

    h1 {
      margin-bottom: 20px;
    }
  </style>
</head>
<body>

  <h1>Column Count and Gap</h1>

  <div class="article">
    <p>
      CSS Multi-column Layout makes it possible to arrange
      content into multiple columns.
    </p>

    <p>
      The column-count property specifies the desired number
      of columns in the container.
    </p>

    <p>
      The column-gap property controls the spacing between
      the columns.
    </p>

    <p>
      The column-rule property adds a visual separator
      between the columns.
    </p>
  </div>

</body>
</html>
```

**Expected Output:**
- Content flows into three columns.
- There is a `30px` gap between columns.
- A divider appears between columns.

## 9. Common Mistakes

- Confusing `column-count` with `grid-template-columns`.
- Assuming column count always remains fixed on smaller screens.
- Forgetting `column-gap`.
- Using `column-width` and `column-count` without understanding how the browser combines them.
- Applying multi-column layout to content that needs explicit card placement.

## 10. Interview Questions

**Q1. What is `column-count`?**  
A multi-column property that sets the desired number of vertical columns in a container.

**Q2. What is `column-gap`?**  
A gap property that sets the horizontal space between adjacent columns.

**Q3. What is `column-width`?**  
A property that suggests an ideal minimum width for each column so the browser can compute how many fit.

**Q4. What is the `columns` shorthand?**  
A shorthand property for `column-width` and `column-count` (in either order, e.g., `columns: 3 250px`).

**Q5. What is `column-rule`?**  
A shorthand (`width style color`) for drawing a separator line inside the gap between columns.

**Q6. What happens when `column-count` is `auto`?**  
The browser derives the column count from `column-width` (if set) and available container space rather than enforcing a fixed count.

**Q7. What is the difference between `column-count` and `grid-template-columns`?**  
`column-count` flows sequential content into balanced columns automatically, whereas `grid-template-columns` defines explicit track sizes and row/column coordinates for grid items.

## 11. Practice Problems

1. Create a three-column article.
2. Change the count to two.
3. Add a `40px` gap.
4. Add a column rule.
5. Try `column-width`.
6. Try the `columns` shorthand.
7. Make the columns responsive.

## Quick Revision

- `column-count` controls the desired number of columns.
- `column-gap` controls space between columns.
- `column-width` suggests an ideal column width.
- `columns` is a shorthand.
- `column-rule` creates a divider.
