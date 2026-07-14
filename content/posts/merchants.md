+++
title = 'Merchants'
date = 2026-07-13T22:53:50+03:00
draft = true
+++

The title and content of the article is directly based on another article by DHH titled ["Merchants of Complexity"](https://world.hey.com/dhh/merchants-of-complexity-4851301b) that I read probably around the time it was written, which is almost 2 years ago. I'll be expressing a vaguely similar sentiment that includes both JS and AI. I'll explain later why these two, but you might be able to guess anyway.

## Context

2024 was a year in which I started getting sick of JS/TS, and it wasn't because of the language itself but because of (the majority of) its community which I've been following and engaging with. The general philosophy of the average JS developer involves `npm install`ing whatever gets the job done even if that dependency might be one or two small functions that could've been written by hand. Also, the "learning" experience mostly involve chasing after the trendy framework of the month, trying it out, maybe even getting excited about and embracing it in a side project or two... until the new hotness comes out and the cycle repeats.

The biggest problem that is also the most relevant to this article, is that JS and its frameworks have a whole ecosystem around it where SaaS companies are _gaslighting_ you into thinking that any kind of work is hard and scary, and they can "help" you offload that work by subscribing to their service. Backends, databases, object storage, CI/CD, etc. all have wrapper services that primarily target frontend devs as their customer base. This is where DHH's idea of "merchants of complexity" comes in, although he thinks it also applies to even more stuff like microservices or modern JS/TS requiring a build step.

## JS and AI

I have this _feeling_ that the AI ecosystem is not that different to JS in the sense that a new hotness comes out every couple of weeks, new buzzwords come out of nowhere, and a lot of gaslighting - or at least FOMO - is being spread by companies and hype men to hail AI as Lisan al Gaib that all of us should believe in and follow.

You could argue that the "merchants of complexity" idea doesn't apply fully to AI because AI doesn't really add complexity to your application's architecture, i.e., it's not a service that your application runs on per se but rather a tool that writes code for you, but regardless, it's not the complexity aspect I'm focusing on, but rather that it's one part of my job as an engineer that a company tells me I should offload to their service.

Only this time, that part they tell me to offload is _coding!_
