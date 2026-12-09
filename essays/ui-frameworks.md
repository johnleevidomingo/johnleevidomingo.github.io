---
layout: essay
type: essay
title: "Why Build From Scratch? UI Frameworks in Class Detective"
# All dates must be YYYY-MM-DD format!
date: 2026-12-08
published: true
labels:
  - Software Engineering
  - Bootstrap
  - Tailwind CSS
---

<img width="800px" class="img-fluid rounded mx-auto d-block" src="../img/ui-frameworks-comparison.png" alt="The same course card built with plain HTML, Bootstrap 5, and Tailwind CSS">

## Same Content, Three Different Results

The image above shows the same course card built three ways. On the left is plain HTML with no CSS. It works, but it looks like a website from 1998. In the middle is Bootstrap 5, and on the right is Tailwind CSS. All three have the same content. The only difference is the styling tool.

That's what a UI framework does. It's a library of ready-made styles and layout tools, so you don't have to write every rule yourself. The question is whether it's worth learning one, or whether you should just learn raw HTML and CSS.

## Doing It by Hand

To make one nice-looking button with plain CSS, you need to write something like this:

```html
<button class="my-button">Add to plan</button>

<style>
  .my-button {
    background: #0d6efd;
    color: white;
    padding: 6px 12px;
    border: none;
    border-radius: 6px;
  }
  .my-button:hover {
    background: #0b5ed7;
  }
</style>
```

That's a lot of code for one button. Now imagine doing that for every form, navbar, and card on a site, and then making all of it work on phones too. Plain CSS gives you full control, but you pay for it in time.

## Bootstrap: Ready-Made Pieces

Bootstrap was created at Twitter in 2011 and is one of the most popular UI frameworks. It gives you pre-built components with simple class names. The same button becomes one line:

```html
<button class="btn btn-primary">Add to plan</button>
```

We used Bootstrap 5 in class, and the biggest benefit was the grid system. Making a page that rearranges itself on a phone takes real work in plain CSS. With Bootstrap, it's a few classes like `row` and `col-md-6`. The downside is that Bootstrap sites tend to look alike, and changing its default look can feel like fighting the framework.

## Tailwind: Building Blocks Instead of Pieces

For our final project, **Class Detective**, my team used Tailwind CSS instead. Tailwind's website sums up its goal: "Rapidly build modern websites without ever leaving your HTML." Instead of whole components like `btn`, it gives you small utility classes, each doing one thing:

```html
<button class="rounded-lg bg-emerald-700 px-4 py-2 font-semibold text-white hover:bg-emerald-800">
  Add to plan
</button>
```

This made it easy to give our site its own green UH Mānoa look instead of the default Bootstrap blue. The tradeoff is that the class lists get long. Some buttons on our homepage have more than fifteen classes, which can be hard to read.

## So Is It Worth It?

Yes, but you should still learn raw CSS first. Frameworks don't replace CSS. They're built on it. When something in Class Detective didn't line up, I still had to understand padding, flexbox, and margins to fix it.

What frameworks add is consistency and speed, which matter a lot in software engineering. On a team of four, Tailwind meant everyone used the same spacing and colors without needing a long style guide. New pages matched the old ones automatically. Bootstrap does the same thing with its components.

Plain CSS is the foundation, and a framework is the toolkit you build on top of it. For a real project with a team and a deadline, I wouldn't start without one.

---

*AI use statement: I wrote the essay and let claude polish it up for me.*
