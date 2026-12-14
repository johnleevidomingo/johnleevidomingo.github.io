---
layout: project
type: project
image: img/class-detective-landing.png
title: "Class Detective"
date: "2026-12"
published: true
labels:
  - Next.js
  - TypeScript
  - PostgreSQL
  - Prisma
  - Team Project
summary: "A web app that reads a UH Mānoa student's transcript and shows which courses they are eligible to take, built by a team of four."
---

<img class="img-fluid rounded border mx-auto d-block" src="../img/class-detective-landing.png" alt="Class Detective landing page">
<p class="text-center"><small>The Class Detective landing page</small></p>

## Overview

Every registration period, University of Hawaiʻi students run into the same problem. They find a course they want, then learn they haven't completed its prerequisites. Checking each requirement against your own transcript is slow and easy to get wrong. Class Detective puts course search and prerequisite checking in one place. A student uploads a transcript, and the app marks every course as eligible, expected to be eligible, ineligible, or needing approval. Students can also plan semesters on a weekly schedule, add friends, and find classes they can take together.

I built Class Detective with three teammates, Charles Thompson, Jenna Harrison, and Evan Morgan, as the final project for ICS 314, Software Engineering, in Fall 2026. It is a Next.js and TypeScript application styled with Tailwind CSS. It stores accounts, transcripts, and plans in a hosted PostgreSQL database through Prisma, and it is deployed on Vercel. Course data for Spring 2027 comes from the University of Hawaiʻi's class schedule, and instructor ratings come from Rate My Professors. We ran the project with Issue Driven Project Management. Every task was a GitHub issue with an owner and its own branch, and every change reached `main` through a reviewed pull request that had to pass ESLint, a production build, and more than 100 Playwright browser tests.

<img class="img-fluid rounded border mx-auto d-block" src="../img/class-detective-browse.png" alt="Browse Courses page showing eligibility badges and an expanded course with sections">
<p class="text-center"><small>The Browse Courses page I built, with eligibility badges based on the student's transcript</small></p>

## My Contributions

I owned three parts of the app, and I added a fourth late in the project.

- **Course browsing and course pages.** I built the Browse Courses search page and the individual course detail page. These use Jenna's course API and match Charles's styling. Later I made the search remember its filters when a student goes back to the list, and I improved the layout on phones.
- **Transcript parser.** I wrote the converter that reads a STAR transcript PDF in the browser with pdf.js and turns it into structured JSON course records. Then I added saving those records to the student's profile. The hardest part was the PDF text itself, which often splits a single word into pieces that have to be joined back together. I also upgraded pdf.js to patch a high-severity security vulnerability before our final presentation.
- **Course data source.** When the University's old class availability endpoint started returning errors, I moved our course data to the University's newer class search system so we could show Spring 2027 classes.
- **Classes you can take together.** On the friends side, I built the feature that compares two friends' transcripts, with both students' permission, and lists courses both of them are eligible for.

Along the way I fixed build errors caused by pages that were being prerendered when they needed live data, and I reviewed and merged many of my teammates' pull requests.

<img class="img-fluid rounded border mx-auto d-block" src="../img/class-detective-transcript-parser.png" alt="Transcript upload page showing a PDF transcript converted into a list of courses">
<p class="text-center"><small>The transcript parser turns a STAR PDF into course records the student can review before saving</small></p>

## What I Learned

The biggest lesson was how much of a team project happens outside the code. On my previous team project, a game built in Unity, nobody owned the schedule and I ended up carrying most of the first draft. Class Detective went differently because the work was visible. The project board showed who owned each issue and what was stuck, so problems came up early instead of the night before a deadline. I also learned that changing shared code has a cost. When I switched our course data source, I had to tell Jenna right away, because her API route depended on it.

On the technical side, I now understand how the layers of a modern web application fit together: React pages, API routes, a database schema and its migrations, automated tests in continuous integration, and deployment to a hosting service. I used AI tools heavily on this project, and I learned where they help and where they don't. They made it possible to ship more features than I could have alone. But the code I understand best is the code I debugged myself, like the PDF word-joining problem. Next time I want to write the first version of a feature by hand and use AI to review it.

<img class="img-fluid rounded border mx-auto d-block" src="../img/class-detective-course.png" alt="Course details page with prerequisites checked against the student's transcript">
<p class="text-center"><small>A course details page, with each prerequisite checked against the student's transcript</small></p>

## Links

- [Class Detective project page](https://class-detective.github.io/), with the user guide, developer guide, and milestone history
- [Live application](https://class-detective.vercel.app/)
- [Source code on GitHub](https://github.com/class-detective/class-detective)