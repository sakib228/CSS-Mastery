# 📦 01. What is CSS Box Model?

> **Summary:** The CSS Box Model describes how every HTML element is represented as a rectangular box made of **content**, **padding**, **border**, and **margin**.

## 📚 Table of Contents
- [1. English Explanation](#1-english-explanation)
- [2. সহজ বাংলা Explanation](#2-সহজ-বাংলা-explanation)
- [3. Box Model Diagram](#3-box-model-diagram)
- [4. Basic Example](#4-basic-example)
- [5. Expected Result](#5-expected-result)
- [6. Real-Life Use Cases](#6-real-life-use-cases)
- [7. Common Mistakes](#7-common-mistakes)
- [8. Interview Questions](#8-interview-questions)
- [9. Practice Problems](#9-practice-problems)

---

## 1. English Explanation

The **CSS Box Model** describes how every HTML element is represented as a rectangular box on a webpage. Each box consists of four layers:

1. **Content** — Text, images, or other content inside the element.
2. **Padding** — Space between the content and border.
3. **Border** — A visible or invisible edge surrounding the padding and content.
4. **Margin** — Space outside the border, separating the element from others.

## 2. সহজ বাংলা Explanation

CSS Box Model হলো HTML element-এর চারপাশে জায়গা কীভাবে তৈরি হয় তার নিয়ম। একটা element-এর ভেতর থেকে বাইরের দিকে:

- **Content:** আসল লেখা বা image।
- **Padding:** content-এর চারপাশের ভেতরের ফাঁকা জায়গা।
- **Border:** content ও padding-এর চারপাশের সীমানা।
- **Margin:** element-এর বাইরে অন্য element থেকে দূরত্ব।

## 3. Box Model Diagram

```text
┌──────────────────────────── MARGIN ────────────────────────────┐
│  ┌──────────────────────── BORDER ──────────────────────────┐  │
│  │  ┌──────────────────── PADDING ───────────────────────┐  │  │
│  │  │                                                    │  │  │
│  │  │                    CONTENT                         │  │  │
│  │  │                                                    │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
