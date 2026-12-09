---
layout: essay
type: essay
title: "The Usual Suspects: Design Patterns in Class Detective"
# All dates must be YYYY-MM-DD format!
date: 2026-12-08
published: true
labels:
  - Software Engineering
  - Design Patterns
  - TypeScript
---

<img width="600px" class="img-fluid rounded mx-auto d-block" src="../img/design-patterns/adapter-diagram.png" alt="Diagram showing PDF and CSV transcripts passing through adapters into one shared transcript format">

## Every Detective Knows the M.O.

A good detective doesn't solve every case from scratch. They recognize patterns, like "this looks like an inside job," and already know what to look for. Programmers do the same thing with design patterns.

A design pattern is a proven, reusable solution to a common problem in software. It isn't code you copy and paste. It's a general approach with a name, like Singleton or Adapter. The idea comes from the 1994 book *Design Patterns* by the "Gang of Four," which borrowed it from the architect Christopher Alexander. He described a pattern as "the core of the solution to that problem." The names also help teams talk. Saying "use an adapter" is faster than explaining the whole idea.

## Opening the Case Files on Class Detective

This semester my team built **Class Detective**, a web app where UH Mānoa students upload their transcript to see which courses they can take, browse classes, and plan semesters with friends. We didn't plan to use design patterns, but when I looked back through our code, I found four.

### Case #1: Singleton

A Singleton makes sure only one copy of something exists. We use it for our database connection in `lib/prisma.ts`, so the app doesn't open a new connection every time it needs data:

```ts
if (!globalForPrisma.prisma) {
  globalForPrisma.prisma = new PrismaClient({
    adapter: new PrismaPg({ connectionString }),
  });
}
return globalForPrisma.prisma;
```

The first call creates the connection. Every call after that reuses it.

### Case #2: Adapter

An Adapter converts data from one format into the format the rest of the program expects, like a travel plug adapter. Students can upload their transcript as a PDF or a CSV, which are very different formats. I worked on the PDF converter, which turns the text on a PDF page into transcript JSON. A second converter does the same for CSV files. Because both produce the same JSON, the eligibility checker, dashboard, and planner don't need to know which file type was uploaded.

Our `useCourses` hook works the same way for class data. It cleans up the raw data from the course API so the course search page always gets the same shape.

### Case #3: Factory and Strategy

For the friends feature, we wrote a `FriendService` interface and two factory functions that create objects matching it:

```ts
createFriendService(fetch);              // uses the real server
createMockFriendService({ students });   // fake version for testing
```

Since both follow the same interface, the page can use either one without knowing the difference. Swapping between interchangeable versions like this is the Strategy pattern. It let us test the friends page without a real database.

### Case #4: Observer

In the Observer pattern, part of a program watches some data and updates automatically when it changes, like a detective on a stakeout. React works this way. Our course search watches the selected subject, term, and campus:

```ts
useEffect(() => {
  // fetch courses for the selected subject, term, and campus...
  return () => controller.abort();
}, [subjectCode, termCode, campusCode]);
```

When a student picks a new subject, the courses reload and the page updates on its own.

## Case Closed

The biggest thing I learned is that we were already using design patterns before we knew their names. Knowing the names now makes it easier to recognize these problems and explain my solutions to teammates.

---

*AI use statement: I used Claudeto find the design patterns in my team's code and to give me ideas on how to tackle this essay.*