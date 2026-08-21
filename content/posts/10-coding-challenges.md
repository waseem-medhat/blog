+++
title = '10 Coding Challenges'
date = 2026-08-21T20:40:51+03:00
series = ["Am I Rusty Yet?"]
tags = ["Rust"]
draft = true
+++

It's almost universally agreed upon that learning by doing is the best way to learn a language or programming in general. So, it felt obvious to do the same when learning Rust. To spare myself the time and effort of coming up with project ideas, I decided to go with [codingchallenges.fyi](https://codingchallenges.fyi/), a website that has a lot of "build your own X" type of projects.

## The Projects

I started with very simple projects to gradually get comfortable with Rust then decided to narrow my focus on networking, so the ones I ended up building were:

- JSON parser
- Linux coreutil clones: `cat`, `cut`, `uniq`, `wc`, `which`
- Networking tools: echo server, DNS resolver, port scanner, `traceroute`

I didn't work very linearly on them, so I hopped between them multiple times, making partial progress on one then jumping to another and coming back to the first one later, etc. At the time of writing, they either mostly or completely meet the challenge requirements. I even managed to slightly extend some of them beyond the requirements and closer to the original tools they're based on.

## Learnings

I won't go into the specifics of every project, but needless to say, they were great opportunities to get more comfortable with Rust as a language and its toolkit, e.g., testing. They also gave me some practice with popular crates like, to name a few, `clap` for CLIs, `anyhow` for simple error handling, and `socket2` for low-level sockets.

I'm particularly happy with the collection of networking tools that I found on the site and completed so far. One of the goals I had with these projects and Rust in general is to learn (at least) one domain that is different — and probably more low-level — than the web that I've grown comfortable with. So, it has been refreshing to do some networking, working more directly with sockets, sending and parsing messages through different protocols like TCP, UDP, ICMP, and DNS.

## What's Next

Since I don't work linearly, I'll probably both improve the current projects while also picking new ones from the site. With my new focus on networking, I'll definitely have my next projects within the same realm.

But building without theoretical understanding is not always a great idea! I found and already partially read a couple of books, including _The Book_ of course, but I wasn't able to finish any of those to report them here. So, my next article in the series is probably gonna be about a reading, unless I end up writing 10 more projects first!

Perhaps the most fundamental realization is that I'm warming up to Rust and becoming a bit more comfortable and even productive with it, at least for the scope of projects I'm currently building. So, I'm feeling eager to get even better at the language and build bigger projects with it.
