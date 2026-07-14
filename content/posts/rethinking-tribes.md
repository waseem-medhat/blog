+++
title = 'Rethinking Tribes'
date = 2025-09-06T01:48:35+03:00
categories = ['Blog']
+++

One of my favorite articles about programming is [3 Tribes of
Programming](https://josephg.com/blog/3-tribes/). The idea intrigued me and I
[contemplated it in my own writing](/posts/article-3-tribes-of-programming/).
Back then, as I wrote in my own article, my thinking mostly fit into the "poet"
tribe but gradually started to see the value of the "maker" mindset. But I
never had any interest for the "hacker" kind of programming: working closer to
the hardware, optimizing code for memory or CPU efficiency, etc. I am also not
that much of a maker: I do sympathize that code is meant to be shipped, but I'm
not exactly good at making full-fledged products.

Apart from my own experience, I've followed a lot of discourse and participated
in some myself. So many different, contradicting opinions around languages,
design, readability, quality, performance, product value, etc., which I'd argue
are less helpful than they could be.

All this has left me thinking about some things, which I try here to put into
words and make sense of.

## Every Tribe Is Flawed

Because I had varying amounts of contact with each tribe, I now see the value in
each one, and I also see that each value translates almost directly to flaws in
other tribes:

- **Poets**: Chasing a form of elegance or poetry in your code takes time that
  hinders your ability to ship and can also come at the cost of suboptimal
  performance. Also, a poet's terse function that leverages the type system in a
  smart way might not be easily readable or maintainable for their teammates.
- **Hackers**: Optimizing for memory or CPU also slows shipping and can result
  in unreadable code. In some cases, hackers that hate "bloated" dependencies
  end up writing their own half-baked version of them in their codebase, which
  needs to be directly maintained.
- **Makers**: Focusing too much on shipping and only shipping makes programming
  in a (kinda sad) state where it is less of a craft and more of a "means to an
  end". It also can push a codebase toward being a slow and unmaintainable mess.

Seems obvious? Maybe. But it implies is that if you belong to a certain tribe,
you're basically okay with certain flaws, or you just don't care about them
because they're not the ultimate goal of your tribe (or worse, you pretend they
don't exist).

Now to discuss the bigger problem...

## Tribalism Is Flawed

I'd be misguided if I said that tribalism, especially in tech, is a new
phenomenon. We all have heard of Vim vs. Emacs, no? I _will_ say, however, that
tribalism might have been fueled to a greater extent recently thanks to social
media and the pervasive practice of "rage bait" and engagement farming.

This might be worth another full article, but I have to rant here about the
state of tribalism on the internet nowadays. Influencers and random people like
to state their opinions in the most inflammatory ways possible. The opinions
themselves can have some truth underneath, but they're usually overgeneralized.

It is a common communication issue where two parties are arguing opposing
opinions when, in fact, they're not thinking about the same thing. For example,
since most software engineering nowadays happen on the web, some people might
assume that their opinions or best practices are always valid, ignoring that
this thinking might not work for, say, embedded or game development. And again,
this is exacerbated by the current state of social media where the louder, more
inflammatory takes get more engagement, which led us to this vicious cycle that
led me to seriously consider abandoning most tech discourse and content.

## Why Settle for One?

I can't say this as a blanket statement that everyone should follow. Otherwise,
I'd be making the same mistake I just criticized. But maybe this might be the
best course of action _for me_. Maybe it's because I'm still a junior and have
many gaps to close in diverse programming subdomains, or it might be more
beneficial for my current job where I get to wear many hats. There is also a
chance that this is just how my brain works, and whenever I try to specialize,
it fights me to try other things.

To bridge the gap between myself and the hacker tribe, I've been learning Rust.
I won't turn this into a Rust impressions article, but I found it to be great
for that purpose. It's a systems programming language with some familiar
functional patterns and types but also has a lot of education baked into the
toolchain, whether it's the borrow checker or Clippy lints or the
documentation.

It's a great experience getting into a kind of iterative loop that is new (to
me) which is looking for performance bottlenecks and trying to optimize them,
or trying to do as little copying as possible without violating Rust's
ownership rules. More interestingly, I feel like a beginner once again because
I've gained a level of comfort working at a certain level of abstraction, and
now I'm going down to a level where I haven't built any serious project before.

So, yes, I think I'd be doing myself a disservice to limit my thinking to one
tribe... or even two!
