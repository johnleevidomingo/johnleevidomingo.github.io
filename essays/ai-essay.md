---
layout: essay
type: essay
title: "Spotter, Not Lifter: My Use of AI in ICS 314"
# All dates must be YYYY-MM-DD format!
date: 2026-12-10
published: true
labels:
  - Software Engineering
  - AI
  - ICS 314
---

## I. Introduction

AI changed how I took ICS 314, sometimes for the better and sometimes not. Large language models can now explain a concept, write working code, and debug an error from a screenshot in seconds. That raises a real question for a software engineering class: if the tool can do the work, what is the student supposed to learn?

I am a returning student and a Marine Corps veteran. I also work full time as a cloud point processor, turning LiDAR scans into 2D CAD drawings. Time is the resource I have least of, so I leaned on AI heavily this semester. That makes me a good case study for both what it does well and what it costs.

The main tool I used was **Claude**, in the web and desktop apps. Near the end of the semester I also used it in an agent mode where it could clone our team repository, run the code, and hand me back git branches.

## II. Personal Experience with AI

I used AI for most of the course, but not evenly. It did the most for setup, debugging and the final project, and I tried to rely on it least for anything timed.

### 1. Experience WODs

This is where I used AI the most. For the Island Snow and Murphy's Bar and Grill rebuilds, I pasted the assignment page and asked, "Give me the page.tsx for this layout using react-bootstrap." Most of my time went to environment problems, not layout. Claude traced a "next is not recognized" error to packages I had installed in the parent folder instead of `my-app`. It also spotted that my project lived in a OneDrive-synced folder, which was slowing Turbopack and locking files.

For the Digits WOD, Claude cloned the course template and caught that the instructions said `global.css` and `NavBar.tsx` when the real files were `globals.css` and `Navbar.tsx`. **Benefit:** I stopped losing hours to setup. **Cost:** I often finished a round by following steps instead of understanding them, which showed when I had to redo it from a clean `main` branch.

### 2. In-class Practice WODs

For practice WODs, I used AI as an assistant, not as a shortcut. Before the semester started, I asked Claude to build me a timed map/filter/reduce trainer that ran my code against test cases with a two-minute cap. When I got a problem wrong, I asked it to explain why instead of handing me the answer, and then I tried the problem again myself. Used this way, AI made practice harder, not easier, and it was one of the most useful ways I used it all semester.

### 3. In-class WODs

I did use AI during some graded in-class WODs. A timed WOD is supposed to show what I can do on my own, but a few times I got completely stuck and couldn't see a way forward, so I asked AI for the next step. That got me to the finish line, but it also showed me which material I hadn't really learned. Getting stuck mid-WOD usually meant I had only followed the steps during the experience, not practiced them myself.

### 4. Essays

I used Claude to polish my technical essays, including the coding standards essay. That one connected the Navy Correspondence Manual from my Marine Corps admin job to CAD layer standards at work and ESLint rules. My prompt was roughly, "Polish my ICS 314 coding standards essay, using my Marine Corps and LiDAR background." Claude also ran ESLint on the essay's sample code so the errors shown were real output. **Benefit:** it found a connection between my jobs I would not have put into words. **Cost:** the first draft guessed at my reactions, so I had to rewrite those parts to make them true.

### 5. Final Project

Our team built **Class Detective**, a web app that tells UH Mānoa students which courses they are eligible for based on their transcript. AI assisted with nearly all of my contribution:

- **Course data.** Claude found that UH's old class availability endpoint returned 502 errors and switched us to the Banner "Browse Classes" system for Spring 2027 data.
- **My issues.** The Browse Courses search page (#5) and the course detail page (#6), built on Jenna's course API and matched to Charles's styling.
- **Transcript parser.** A PDF-to-JSON converter using pdfjs-dist, tested against two fictional sample transcripts Claude generated.

<img class="img-fluid rounded border mb-2" src="../img/class-detective-transcript-parser.png" alt="Class Detective upload page showing a PDF transcript converted into a list of courses">
<p class="text-muted small mb-4">The PDF-to-JSON transcript parser: a STAR transcript PDF turned into course records for review.</p>

- **Friends feature.** Database tables and API routes so students can share plans and find classes they can take together.

<img class="img-fluid rounded border mb-2" src="../img/class-detective-friends.png" alt="Class Detective friend page showing classes two students can take together">
<p class="text-muted small mb-4">The friends feature: students share a semester plan and see which classes they can take together.</p>

- **Fixes.** Before our presentation, a session-expiry race condition that caused 500 errors, and a high-severity pdfjs-dist vulnerability.

- **Fixes.** Before our presentation, a session-expiry race condition that caused 500 errors, and a high-severity pdfjs-dist vulnerability.

**Benefit:** I contributed far more features than I could have alone. **Cost:** I understand the shape of that code better than its details, and I am still not confident with git on my own.

### 6. Learning a Concept or Tutorial

For the PostgreSQL and Prisma experiences, I asked, "Walk me through E43 on Windows." Claude noticed the assignment's link now pointed to a Prisma 8 guide with renamed commands, while our projects used Prisma 7. It also warned me that the guide's `sslmode=require` would fail on a local database. **Benefit:** the tutorials stopped breaking on me. **Cost:** I followed a lot of commands without reading the official docs myself.

### 7. Answering a Question in Class or in Discord

I did not use AI to answer other students' questions in class or Discord. Most of my time went into my own work, and I would rather not post an AI answer I could not explain if someone followed up.

### 8. Asking or Answering a Smart Question

I did not use AI for smart questions. When I was stuck, I asked Claude directly instead of posting a question, which is faster but meant I rarely practiced writing a good question for people.

### 9. Coding Example

I often asked for small examples, such as "Show me how to query only the logged-in user's contacts with Prisma." The answer, `prisma.contact.findMany({ where: { owner } })`, replaced a hardcoded array left over from an earlier assignment. Short examples like this were the most useful, because I could read every line.

### 10. Explaining Code

I used Claude to explain teammates' code before building on it, and to explain errors. When our build broke, it explained that Next.js's `cacheComponents` setting needs `Suspense` boundaries around pages with dynamic URL segments. That is something I would not have found quickly on my own.

### 11. Writing Code

For writing code, I treated Claude more like a pair programmer than a tutor. It wrote most of the code I committed this semester, and my job was to review it, test it, fit it into my teammates' work, and push it. This is the area where I'm least comfortable with how I used AI. It helped our team ship features we couldn't have built in time otherwise, but I wrote far less code myself than the course intends, and I felt that gap whenever I had to code without it. Toward the end of the semester, I started asking it to explain each change before I committed it, so I understood what I was pushing.

### 12. Documenting Code

For documentation, I used Claude as an assistant to draft the developer README for our repo and the User Guide on our project site for Milestone 2. For the guide, it ran the app locally, captured screenshots of ten pages with Playwright, and listed known limitations honestly, such as features that weren't working yet on the live site. I reviewed the drafts, fixed anything that didn't match how the app actually behaved, and merged them into our site. Benefit: our documentation was thorough and up to date at a busy point in the project. Cost: because I didn't write it from scratch, I learned less about how to structure good documentation myself.

### 13. Quality Assurance

For quality assurance, Claude acted as an assistant reviewer. It set up GitHub Actions CI for our repo to run lint, build and Playwright tests on every push, and it helped me fix the ESLint errors that came up. When I asked it to review teammates' pull requests, it caught a term-code bug in #79 before it was merged, which I then flagged for the team. Benefit: our main branch stayed buildable, and bugs were caught before they reached the live site. Cost: I relied on it to tell me what was wrong instead of learning to read the lint and test output myself.

### 14. Other Uses

- **Git recovery.** When I ran `git checkout main` with uncommitted changes, Claude walked me through recovering without losing work.
- **Merge conflicts.** It merged a teammate's rewrite of our site's index.md with my User Guide section.

## III. Impact on Learning and Understanding

AI widened what I learned but made it shallower. I now understand how the pieces of a modern web app fit together: Next.js pages, API routes, Prisma models, a hosted Postgres database, CI on GitHub Actions and deployment to Vercel. I doubt I would have seen all of that working in one semester without help.

The depth is where I fell short. Because Claude wrote most of my code, I can explain what a feature does and roughly how, but I would struggle to rebuild it from scratch. Timed WODs exposed this most clearly. The material I had actually typed and debugged myself came back fast; the material I had only followed did not.

The best learning happened when AI explained something specific to my situation, like a confusing error or a teammate's code. The worst happened when I asked it to just do the task. The tool was the same in both cases, the difference was how I used it.

## IV. Practical Applications

I already use the same habits outside class. At work I process LiDAR point clouds into CAD drawings for survey and utility clients. I use AI to explain unfamiliar CAD commands, survey terms and point classification settings, and to draft small scripts for repetitive steps. The rule I learned in ICS 314 applies there too: AI is useful when I can check its answer, and risky when I cannot. A wrong line on a utility drawing has real consequences, so I verify everything against the data.

I also use it on my personal project, a sandbox MMO in the Godot engine, to explain engine features and sketch out systems before I build them.

## V. Challenges and Opportunities

### Challenges

- **Outdated or wrong instructions.** Course pages go stale, and AI makes its own mistakes. Claude was right about the Prisma 7 versus 8 mismatch, yet some of its first drafts guessed at file names or layout details from a cut-off screenshot. I had to learn to check.
- **Team coordination.** AI-generated code can quietly change a teammate's work. When Claude switched our course data source, I had to tell Jenna, because her API route depended on it. AI made it easy to produce a lot of code quickly and harder to keep the team in sync.
- **Over-reliance.** The biggest challenge was me. When I was tired or behind, "just write it" was always one prompt away.

### Opportunities

- AI can make practice harder, not just easier, as the timed drill trainer did.
- It can review code, catching bugs like the #79 term-code error before they reach `main`.
- It lets a small team attempt a project with real data, a real database and real users, which is closer to industry work.

## VI. Comparative Analysis

AI-enhanced learning was faster and covered more ground; traditional learning stuck better. I learned C++, Java and Python mostly the traditional way, so I can compare the two.

|  | Traditional (docs, lectures, trial and error) | AI-enhanced |
| --- | --- | --- |
| Speed | Slow; setup problems could cost an evening | Fast; most errors solved in minutes |
| Retention | High, because I struggled through it | Lower, unless I made myself redo the work |
| Engagement | Frustrating when stuck | Engaging, but easy to go passive |
| Breadth | Limited to what I could figure out | A full-stack app with CI and a hosted database |
| Skill shown in WODs | Strong | Weak where I had only followed steps |
{: .table .table-bordered .table-striped}


The athletic software engineering model of ICS 314 is actually a good counterweight to AI. Experience WODs let me learn with any help I wanted, and timed in-class WODs tested whether any of it stuck. That structure showed me my own gaps more clearly than a grade on take-home work would have.

## VII. Future Considerations

AI will be part of software engineering from here on, so the question for courses is how to use it, not whether. A few things I expect and hope for:

- **Agents, not just chat.** By the end of the semester, Claude was cloning our repo, running tests and handing back branches. Students will need to review AI work the way a senior engineer reviews a junior's pull request.
- **Reading code matters more.** If AI writes more of the code, the core skill shifts toward reading, testing and judging it.
- **Clear rules per assignment.** My other classes treat AI very differently. In ICS 311, using an LLM to summarize topics for notes counts as plagiarism. ICS 314 encourages it with disclosure. Both make sense for their goals, but students need each rule stated clearly.
- **Honest disclosure.** Logging AI use, as ICS 314 asks in estimation logs and essays, should become normal practice.

## VIII. Conclusion

AI was a powerful assistant in ICS 314. It let me build far more than I could have on my own, but it also let me skip learning I needed. Both are true, and the timed WODs made the second one impossible to ignore. Getting stuck under the clock showed me exactly which skills I had practiced and which I had only watched AI do.

My recommendations:

1. **For students:** ask AI to explain before you ask it to write. Retype small examples instead of pasting them, and redo any WOD round you only followed.
2. **For students on teams:** tell teammates when AI changes code they depend on, and review AI pull requests as carefully as human ones.
3. **For the course:** keep the WOD structure, since it is the best check on over-reliance. Consider one experience where students must review and fix AI-written code, because that is now a core job skill.
4. **For myself:** next semester I want to write the first version of my code by hand and use AI to review it, not the other way around.