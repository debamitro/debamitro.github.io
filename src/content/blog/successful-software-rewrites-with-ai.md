---
title: "Successful Software Rewrites With AI"
date: 2026-10-21T16:22:26-04:00
tags: ["ai", "rewrite", "engineering"]
---

Last year in August I wrote a [blog post](/blog/lets-rewrite-in-the-age-of-ai/) where I predicted that it should be possible to do rewrite software projects using AI. Here's an assessment of how much of that came true.

## The one that made the headlines

In the first half of 2026, Anthropic rewrote the entire [Bun javascript engine](https://bun.com) from Zig to Rust. Details are in [Jared Sumner's blog post](https://bun.com/blog/bun-in-rust). The important part is that it was done in about two weeks by one human engineer and a bunch of Claude Fable agents. It is true that the engineer was the original author of Bun. But there was no way this could have been done in the pre-AI era. It would have taken many engineers and years to complete such a task. Because, not only is it error-prone, it also has a 'moving target' problem. Suppose you rewrite it by hand by staying up at night. When you are done after a few months, the original software has changed. Bugs have been fixed and new features have been added. You catch up, and fall behind. This continues for a while until you run out of time or money.

The success of this particular project is proven by the fact that multiple AI coding agents like Claude Code, OpenCode etc were built on Bun, and they have continued to work seamlessly as the rewrite happened.

## More examples collected by Gergely Orosz

Honestly I wouldn't have written this blog post if I didn't watch [Gergely Orosz's talk](https://youtu.be/Ru99FGJ_yuE?si=x-TPCVe6s4vAjPT8) where he mentioned the following examples of software rewrites:

* Asana migrated their old testing system which used Enzyme and replaced it with the React Testing Library. They used Codex for the job and [their blog post](https://openai.com/index/asana) notes that they saved almost $6M as compared to what it would have taken a human team to do this.
* It seems Airbnb did something similar last year as well
* Uber migrated their tests from JUnit 4 to JUnit 5 [in 4 months](https://www.uber.com/gb/en/blog/junit-migration/). It is interesting to note that they used an open-source refactoring system called [OpenRewrite](https://github.com/openrewrite) for the effort. Even with that kind of a system, rewriting 600,000 tests correctly in four months is beyond the capability of human teams.

## A tech influencer rewrote the TypeScript compiler

Nearly a month ago [Theo](https://x.com/theo), a popular tech influencer rewrote the TypeScript compiler, checker and LSP server to Rust.

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">Announcing tsc-rs (aka ts-rust), my complete rewrite of the Typescript compiler, type checker, and LSP, all in Rust.

This is a project I've had agents working on for 5 months now. I burned ~$400k of Codex tokens and got nowhere. Burned ~$20k of Opus and got there in 2 weeks.

I have not read a single line of the code.

tsc-rs is an open source drop-in replacement for tsc, and it's available now.</p>&mdash; Theo - t3.gg (@theo) <a href="https://x.com/theo/status/2107789940482621795?ref_src=twsrc%5Etfw">October 7, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

## Cloudflare did two rewrites

Earlier in the year, Cloudflare [rebuilt Next.js on top of Vite](https://blog.cloudflare.com/vinext/). It was done by one human engineer in a week. This was not a change in the underlying language or framework, unlike the previous examples. This was a different product with identical behavior as the original one - almost like Bun and Deno being replacements for Nodejs. Vinext is being maintained to be compatible with Nextjs, and [AI is making that possible](https://blog.cloudflare.com/vinext-nextjs-on-vite).

Recently, they also [rewrote the TypeScript compiler to Rust](https://blog.cloudflare.com/typescript-rust-port). This has been a collaborative effort between Cloudflare, VoidZero. Theo and Max Schwenk, as explained in the blog.

## What's coming up

There are reports on multiple blogs which talk about Microsoft rewriting some parts of the Windows UI from React Native to the low-level WinUI library. I couldn't find an official engineering blog yet. I think many tech companies have wished to rewrite their software for maintainability or performance. The availability of AI agents can turn those wishes into real plans.  We'll see more successful examples of these plans getting executed in the coming months.

At the same time - I believe humans are competitive. Now that machines have achieved a milestone first, humans might want to beat it. It is entirely possible that rewriting becomes part of standard software engineering practice, and we see humans doing it both with and without involving AI tools.