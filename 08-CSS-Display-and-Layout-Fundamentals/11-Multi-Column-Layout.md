# 📰 11. CSS Multi-Column Layout

> **Summary:** CSS Multi-column Layout flows continuous text or article content into newspaper-style vertical columns using `column-count`, `column-width`, `columns`, `column-gap`, `column-rule`, and `column-span`.

## 📚 Table of Contents
- [1. What Is Multi-Column Layout?](#1-what-is-multi-column-layout)
- [2. Why Use Multi-Column Layout?](#2-why-use-multi-column-layout)
- [3. How It Works](#3-how-it-works)
- [4. Important Properties](#4-important-properties)
- [5. Multi-Column Example](#5-multi-column-example)
- [6. Column Spanning](#6-column-spanning)
- [7. Responsive Multi-Column Layout](#7-responsive-multi-column-layout)
- [8. Multi-Column vs Grid](#8-multi-column-vs-grid)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)
- [Quick Revision](#quick-revision)

---

## 1. What Is Multi-Column Layout?

**English Explanation:**  
CSS Multi-column Layout is a layout system that allows content to flow from one column to another, similar to newspaper or magazine layouts.

**সহজ বাংলা Explanation:**  
Multi-column layout দিয়ে একটি content-কে newspaper-এর মতো একাধিক column-এ ভাগ করা যায়। Content প্রথম column থেকে শুরু হয়ে জায়গা শেষ হলে পরবর্তী column-এ flow করে।

## 2. Why Use Multi-Column Layout?

- Display long articles in multiple columns.
- Create newspaper-style layouts.
- Improve reading layout for selected content.
- Arrange text into multiple vertical columns.

## 3. How It Works

```css
.article {
  column-count: 2;
}
```

এখানে `article`-এর content দুইটি column-এ flow করবে।

## 4. Important Properties

| Property | Purpose |
| :--- | :--- |
| `column-count` | Sets the desired number of columns. |
| `column-width` | Suggests an ideal column width. |
| `columns` | Shorthand for column width and count. |
| `column-gap` | Controls space between columns. |
| `column-rule` | Adds a divider between columns. |
| `column-span` | Allows an element to span columns. |

## 5. Multi-Column Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Multi Column Layout</title>

  <style>
    .article {
      column-count: 3;
      column-gap: 30px;
      column-rule: 2px solid #ccc;
    }
  </style>
</head>
<body>

  <h1>CSS Multi-Column Layout</h1>

  <div class="article">
    <p>
      CSS is used to style webpages and control their layout.
      Multi-column layout allows text to flow across multiple columns.
    </p>

    <p>
      This layout is useful for newspaper-style articles and
      long text content where a multi-column reading experience
      is appropriate.
    </p>

    <p>
      Developers can control the number of columns, their width,
      and the spacing between them using CSS properties.
    </p>
  </div>

</body>
</html>
```

**Expected Output:**  
The text will flow through three columns when enough space is available.

## 6. Column Spanning

`column-span` allows an element to span across columns.

```html
<div class="article">
  <h2 class="heading">CSS Multi-Column Layout</h2>

  <p>
    CSS allows content to flow through multiple columns.
  </p>

  <p>
    This is another paragraph demonstrating multi-column layout.
  </p>
</div>
```

```css
.article {
  column-count: 2;
  column-gap: 30px;
}

.heading {
  column-span: all;
}
```

The heading can span across all columns.

## 7. Responsive Multi-Column Layout

You can change the column count based on viewport width.

```css
.article {
  column-count: 3;
  column-gap: 25px;
}

@media (max-width: 768px) {
  .article {
    column-count: 2;
  }
}

@media (max-width: 480px) {
  .article {
    column-count: 1;
  }
}
```

## 8. Multi-Column vs Grid

| Feature | Multi-Column | Grid |
| :--- | :--- | :--- |
| Main purpose | Flowing content into columns. | Arrange items in rows and columns. |
| Content flow | Sequential column flow. | Explicit grid placement. |
| Best for | Long text. | Cards and page layouts. |
| Row control | Limited. | Strong. |
| Item positioning | Content-driven. | Grid-driven. |

## 9. Common Mistakes

- Confusing multi-column with Grid.
- Using multiple columns for unrelated cards.
- Setting too many columns on small screens.
- Forgetting the column gap.
- Assuming content will flow in the same order as a grid.

## 10. Interview Questions

**Q1. What is CSS Multi-column Layout?**  
A layout module that flows continuous content across vertical columns like a newspaper or magazine.

**Q2. What is `column-count`?**  
It specifies the desired number of vertical columns into which an element's content is divided.

**Q3. What is `column-gap`?**  
It sets the spacing between adjacent columns (and works across Flexbox and Grid as well).

**Q4. What is `column-rule`?**  
A shorthand (`width style color`) that draws a decorative divider line inside the gap between columns without affecting layout width.

**Q5. What is `column-span`?**  
It controls whether an element breaks out of column flow to span across all columns (`column-span: all`) or stays in one column (`none`).

**Q6. What is the difference between Multi-column and Grid?**  
Multi-column flows sequential prose into balanced columns, whereas Grid arranges independent items across explicit two-dimensional row and column tracks.

**Q7. Where is Multi-column Layout useful?**  
Editorial articles, essays, glossaries, news digests, and long-form reading sections.

## 11. Practice Problems

1. Create an article with two columns.
2. Change the layout to three columns.
3. Add a column gap.
4. Add a column rule.
5. Make the heading span all columns.
6. Make the layout responsive.

## Quick Revision

- Multi-column layout divides content into flowing columns.
- `column-count` controls the number of columns.
- `column-gap` controls spacing.
- `column-rule` adds a divider.
- `column-span: all` allows an element to span columns.
