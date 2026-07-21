+++
title = "Learning Rust the Wrong Way"
date = 2026-07-21T00:08:13+03:00
series = ["Am I Rusty Yet?"]
tags = ["Rust"]
+++

I have already spent roughly 3–4 months learning Rust. During that time, I struggled quite a bit and eventually took a break for about 6 months. Now, however, I'm taking the language more seriously, and I'm reinforcing that intention by starting a series of articles where I document and reflect on my learning journey.

This article is the first, named after a [talk by Ólafur Waage](https://youtu.be/C1QztSyKWYA) whose title _and_ content are apt for what I'm writing here, because no better start to this series than to reflect on the past learning experience and the mistakes I made then!

So, without further ado...

## How I Learned Rust

I went into Rust the way I normally go into any other language with the expectation that I could get a quick overview and then start building things. So, here is what I did in rough chronological order:

1. Read (most of) "The Book" (the [Brown University Fork](https://rust-book.cs.brown.edu/) to be precise). I didn't spend a ton of time on each chapter, but didn't completely skim either.
2. Did (most of) Rustlings. Since it's a companion to the book, I solved the exercises that correspond to the chapters I read.
3. Picked some projects from [codingchallenges.fyi](https://codingchallenges.fyi/challenges/intro/) to save myself the decision paralysis associated with coming up with project ideas. I have them all in a [GitHub repo](https://github.com/waseem-medhat/coding-challenges), and I'm still working on other challenges and improving the ones I already completed.
4. Did a few exercises on [Exercism](https://exercism.org/tracks/rust).
5. [Advent of Code](https://adventofcode.com/), since I was learning Rust near the end of last year.

All in all, I don't think any of these resources were bad. I also had my mind _partially_ in the right place by combining reading, small exercises, and full projects. However, the problems and mistakes were beyond the resources themselves.

## How I Learned Rust _Wrong_

I can think of 3 major mistakes whose combined effect caused me to get frustrated and rage-quit Rust.

### Giving It Too Little Time

Rust is, for the lack of a better word, complicated. Learning it requires a lot of learning... _and unlearning_. Also, even though the documentation and tooling (e.g., the borrow checker, Clippy, etc.) are meant to help, they weren't super intuitive to follow from the get go. Not to mention that building projects feels much slower when the code fails to compile most of the time because of violating the ownership rules and/or using types that didn't quite fit what I wanted to do.

All this to say that 3–4 months were definitely not enough time to give the language a "fair shot" before deciding if it's for me. So, the solution to this problem is the easiest: spend more time reading about Rust and writing things in it. So, I'll do just that!

### Sticking to My Own Mindset

I remember once hearing some advice from ThePrimeagen about going into a language with _its_ mindset, not yours. Ironically, I had to make that exact mistake for the advice to really sink in. There were mainly 2 major blockers in my mindset that I had to let go of:

1. Types: I was a bit thrown off by Rust types being both more abstract _and_ more specific than I'm used to. It's more abstract is because of heavy reliance on traits as well as generics and lifetimes, and yet it has a lot of hyper-specific types that can represent kinda the same thing (from a high-level grug perspective) but have different implications, e.g., `&str` vs. `String`.
2. Low-level programming: I'm admittedly too used to high-level programming. If I want a string I write `"hello"`, if I want a list/array I write `[1, 2, 3]`, etc. I don't think about stack or heap or pointers or allocation while Rust _enforces_ these things at compile time, and I was always being reminded of that through the errors that show up before I was even done writing the code.

Long story short, Rust made lots of things harder than I'm normally accustomed to given my prior experience, so I should try to be more open to that and gradually learn to think at a lower level and work in a way that respects ownership rules.

### Learning Too Many Domains

Rust is already being used in so many domains, which means I could read or build projects in many domains too: web, embedded, cloud, language tooling, even game dev. The only thing I did in that regard was exclude web dev because I want to learn something new, not build another REST API. I simply didn't restrict the list of domains strongly enough.

As an example: one small book that I read but didn't exactly fit under the major learning steps in the first section was one that taught [how to build a Chip-8 emulator](https://aquova.net/emudev/chip8/). It was a fun project, and I picked up a few things from coding along, but I feel would've made more progress if I restricted my reading and building to one or two domains. So, I picked two! The first is cloud and networking, and the second is broadly speaking CLIs which I might narrow down to language tooling.

While continuing with Coding Challenges, I'll be deliberately picking projects that more or less fall into these two domains. So far, I did some of the simple ones, but I'm adding more complexity as I go. I'm also striving to improve the production readiness of these projects through refactoring, optimization, documentation, and feature parity (since they're all clones of other tools).

## What's Next?

I think all these realizations should make me more likely to have a better experience learning Rust this time. I got a few things planned in no particular order:

- Revisit the book and Rustlings. This time, instead of the "general overview" mindset, I'll try to read and learn with much more intent.
- More Exercism tracks. The easy ones weren't much of a challenge once I got the basics of Rust, so I should do more of the medium and eventually the difficult ones.
- More Coding Challenges. As I mention above, I'm picking projects that are in the CLI/tooling or networking categories, adding new projects to the mix, or refining existing ones.
- [Learn Rust With Entirely Too Many Linked Lists](https://rust-unofficial.github.io/too-many-lists), which is both an intriguing way to introduce the language and a tutorial on building linked lists with Rust which I heard is notoriously difficult.
- [Command Line Applications in Rust](https://rust-cli.github.io/book), which seems short but fits my goals of learning how to write better CLI tools.

With that, I conclude the first article in the series, and I look forward to adding more entries to it as I get better at Rust!
