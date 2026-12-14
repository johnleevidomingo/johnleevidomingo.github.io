---
layout: essay
type: essay
title: "Frozen on the Clock: Learning TypeScript One WOD at a Time"
# All dates must be YYYY-MM-DD format!
date: 2026-09-16
published: true
labels:
  - TypeScript
  - Software Engineering
  - Athletic Software Engineering
---

<img width="200px" class="rounded float-start pe-4" src="../img/degree_difficulty.jpg">

## Frozen on the First WOD

About two weeks into ICS 314, I sat down for my first timed in-class WOD and froze. I knew how to program. I had started with C++ and moved on to Java and Python. But TypeScript looked just different enough to throw me off under a clock.

The first thing that tripped me up was the order of a declaration. In Java, the type comes first:

```java
int count = 0;
String name = "John";
```

TypeScript flips it around: first the name, then what it is.

```ts
let count: number = 0;
const name: string = 'John';
```

It's a small difference, but when a timer is running, every unfamiliar detail costs seconds. After a few WODs, this order started to read naturally. ES6 features like `let` and `const`, arrow functions, and template literals also showed up constantly, and they make the code noticeably shorter than the Java equivalent:

```ts
const greet = (name: string): string => `Hello, ${name}!`;
```

## Is TypeScript Good Software Engineering?

Some people say that catching type errors before run time is a kind of cheat, and that a real programmer should just be careful. I see it differently. Catching mistakes early is the whole point of good engineering. In plain JavaScript, passing a string where a number was expected might not break anything until the program is already running, maybe in front of a user. TypeScript flags it the moment I write it. On a team, where I am reading and changing other people's code, types also act as documentation. I can see what a function expects without digging through it. The tradeoff is a little more typing and a compile step, but I think that is a small price for fewer surprises.

## Athletic Software Engineering

ICS 314 teaches programming the way a coach trains athletes. Each week there are WODs, short for "workouts of the day": small programming problems solved against a timer. You practice them at home, then do a new one in class under the clock. If you don't finish in time, it's a DNF, "did not finish," just like in a race.

### Dealing with DNFs

There were WODs I did not finish, and I was hard on myself about it. Instead of staying frustrated, I reflected on what happened and what I could do better, and I kept practicing. Repeating the same WOD after watching the solution helped. The second attempt always felt less like guessing and more like following steps I understood.

### Pressure Is Part of the Job

The WODs are stressful, but when I look at the bigger picture, professional software engineers probably feel the same pressure with deadlines, bugs in production, and code reviews. It also reminds me of my time in the United States Marine Corps. The atmosphere was similar: there was little room for mistakes, and when they happened, you were held accountable. The way we got better there was the same way WODs are designed to work, through repetition until the task becomes second nature.

### Will This Style of Learning Work for Me?

I think it will, as long as I treat it seriously. This education costs money, but more importantly it costs my time, and I don't want to waste either one. Going forward, I plan to do each practice WOD more than once, time myself at home, and review ES6 syntax before class so I'm not seeing it for the first time under the clock. Freezing up on that first WOD was uncomfortable, but it showed me exactly what I need to work on, and that is what I needed.

## A Note on AI Use

I wrote the draft for this essay and used Claude to check my spelling and grammar and to help outline and structure my thoughts.