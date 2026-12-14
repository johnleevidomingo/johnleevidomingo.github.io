---
layout: essay
type: essay
title: "Beyond the Browser: What ICS 314 Taught Me About Software Engineering"
date: 2026-12-10
published: true
labels:
  - Software Engineering
  - Agile
  - Configuration Management
  - Coding Standards
---

## Introduction

When I signed up for ICS 314, I thought it would be a web development class. On paper, it mostly was: we built pages with React, deployed them to Vercel, and stored data in a Postgres database. My team's final project, Class Detective, is a web app that lets UH Mānoa students upload a transcript and see which courses they are eligible to take.

Looking back, though, the web technologies were the least important thing I learned. Frameworks change every few years. The habits behind them don't. This semester taught me how to organize work, how to keep a project's history under control, and how to write code that other people can read. Those skills apply just as much to the Unity game I built with a team last semester and the LiDAR data I process at work as they do to a website.

In this essay I look at three of those ideas: Agile project management, configuration management, and coding standards.

## Agile and Issue Driven Project Management

*Project management* is how a team decides what to build, who builds it, and when it gets done. The older approach, often called "waterfall," plans the whole project up front and then builds it in one long pass. *Agile project management* takes the opposite view. A team works in short cycles, delivers something that works at the end of each cycle, and adjusts the plan based on what it learned. The idea is that nobody fully understands a project at the start, so the plan should be allowed to change.

In ICS 314 we used a specific style of Agile called *Issue Driven Project Management* (IDPM). Every piece of work becomes an *issue*, which is a task written up on GitHub with a short description and an owner. Issues are grouped into *milestones*, which are short deadlines where the team expects a working version of the project. Each issue gets its own *branch* of the code, and when the work is done, it is merged back through a *pull request* that teammates can review. A *project board* shows every issue in columns like "To Do," "In Progress," and "Done," so anyone can see the state of the project at a glance.

On Class Detective, my issues covered the transcript converter that turns an uploaded PDF into structured JSON data, the course information display, and the course search interface. Working this way meant I never had to ask my teammates Charley, Jenna, or Evan what they were working on. The board already told me. It also forced us to break big, vague goals like "make search work" into small tasks that could be finished in a day or two.

Nothing about IDPM depends on the web, and I wish I had known it a semester earlier. In ICS 485, Video Game Design, I was on a team of four building a game from scratch in Unity. Nobody took ownership of the schedule, and the work was never divided up. When our first draft came due, the project had barely moved, and I ended up writing roughly 90% of that draft myself. Only near the end of the semester did two teammates step in to help finish.

IDPM would have caught that problem early. If every feature of the game, like player movement, enemies, or menus, had been an issue with a named owner, and every draft had been a milestone, the project board would have shown weeks ahead that we were behind and that the work was not shared. A board can't make people do their part, but it makes it impossible to ignore when they don't.

IDPM would fit my job, too. I work as a cloud point processor, turning LiDAR scans, which are millions of 3D points captured by a laser scanner, into 2D maps and survey drawings. Each client job could be a milestone, and the steps of that job could be issues: cleaning the raw scan, classifying points as ground, buildings, or utilities, extracting features, and producing the final drawing. When several people touch the same job, a shared board would make it obvious what is finished and what is waiting. The tools are different, but the problem of coordinating people around a deadline is the same.

## Configuration Management

*Configuration management* is the practice of tracking and controlling every change made to a project over time. It answers questions like: What changed? Who changed it? Why? And can we go back to the version that worked yesterday? In software, the main tool for this is a *version control system*. We used *Git*, which records each saved change as a *commit*, along with *GitHub*, a website that hosts a team's shared copy of the code, called a *repository*.

I came into ICS 314 having already used Git with a team: last semester I worked on a game with other developers. What this class added was a more disciplined process around that teamwork. Two people can edit the same file at the same time, and when their changes overlap, Git reports a *merge conflict* that a person has to resolve by hand. Branches helped here. Because each issue lived on its own branch, my work on the transcript converter could not break the course search page while it was half finished. Pull requests added one more checkpoint, since a teammate could look over a change before it reached the main version of the site.

Configuration management matters anywhere files change and more than one version can exist. On my ICS 485 game we did use Git, but a Unity project is not just code. It also includes scenes, textures, 3D models, sound, and the metadata files Unity creates for every asset. With four people, one careless commit to a shared scene could overwrite someone else's work. Large binary files also need extra handling, such as Git LFS (Large File Storage), which keeps big files outside the main history so the repository stays fast. One branch per issue, the way we worked in ICS 314, would have kept unfinished work from colliding.

I see the same problem in survey and CAD (computer-aided design) work. Without a system, a project folder fills up with files named things like `site_plan_final_v2_REVISED.dwg`, and nobody is sure which one the client actually approved. That is configuration management done badly. The ideas from ICS 314, such as one source of truth, a clear history, and a record of who changed what, would solve that problem even though no website is involved.

## Coding Standards

A *coding standard* is a set of rules a team agrees on for how code should look and be written: how to indent, how to name variables, how long a line can be, and which risky patterns to avoid. The rules rarely change whether a program runs. Their purpose is to make code consistent, so anyone on the team can read anyone else's work without first getting used to their personal style. In ICS 314 we enforced our standard with *ESLint*, a *linter*, which is a tool that scans code and flags anything that breaks the rules.

At first, ESLint felt picky. It would complain about a missing semicolon or an unused variable in code that worked fine. Over the semester my view changed. When four people write one app, small differences in style add up fast, and reading a teammate's file becomes slow. With a shared standard, Class Detective's code read as if one person had written it. ESLint also caught real mistakes, like variables I had declared and forgotten about, before they turned into bugs.

Coding standards are not unique to JavaScript or the web. Unity games are written in C#, and Microsoft publishes official C# coding conventions covering naming, layout, and formatting. On a four person game team, following one would have made any teammate's script easier to pick up, especially for the two teammates who joined in late in the semester and had to work in code I had written. Python has a similar guide called PEP 8, and most professional teams in any language adopt one.

The idea even reaches outside of programming. As a Marine Corps administrative clerk, I wrote official correspondence that had to follow a strict format manual, down to margins and how dates were written. In CAD drafting, offices set standards for layer names, line weights, and symbols so that any drafter can open a drawing and understand it. In every case the reason is the same as with ESLint: a shared format lets people spend their attention on the content instead of the style.

## Conclusion

ICS 314 used web development as a vehicle, but it was really teaching how software gets built by people working together. Agile and Issue Driven Project Management gave my team a way to plan and track work. Configuration management with Git and GitHub let four people change the same project without losing each other's work. Coding standards made that shared work readable.

None of these ideas belong to the web. I can already see where they would have helped on my ICS 485 game, in the LiDAR and survey work I do at my job, and in the cybersecurity work I hope to move into, where teams track findings as issues, keep tools and scripts under version control, and follow shared standards so their work can be reviewed and trusted. The specific frameworks we used this semester will probably be replaced in a few years. These habits will still be useful long after that.
