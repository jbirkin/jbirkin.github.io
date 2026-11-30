---
layout: post
title: "Putting an LLM Pipeline under Test"
date: 2026-09-09
categories: data-science
author: Jack Birkin
wip: false
---

## The problem

Ordinary code is testable, because it's a function, meaning that if you give it the same input you
will get the same output. Amelia is a pipeline that [rewrites recipes for families with dietary
restrictions]({% post_url 2026-09-09-amelia-recipe-adaptation %}), and most of its interesting
behaviour comes out of a large language model. Those two facts each create a problem:

1. When choosing how to modify a recipe, **there is no single correct answer**. For a given dietary
   condition, there are usually many ingredients that can be substituted in to maintain compliance.
   For example, if you want to make a pasta dish gluten-free, you could bring in rice pasta or
   chickpea pasta. So asserting a correct answer is difficult and may require an exhaustive list of
   solutions.

2. More problematically, **running the same recipe through the same code twice will produce
   materially different output**. This is an expected result of temperature and model
   non-determinism, but for anyone trying to test and improve the system, it causes an issue. If I
   change the prompt and get a different output, I can't tell whether the output changed due to my
   work, or if it was just the randomness of the model.

And because the output of Amelia is clinical guidance, overcoming these problems is even more
important, because the failure mode harms people. In early versions of the pipeline, substitutions
would leak between members, the recipe rewriting engine might leave in an original non-compliant
ingredient, and niche ingredients would not be flagged by the compliance checker. These were all
things I found from testing, and I had to fix them before putting the model into production.

## Approach

There were three layers to my approach, each answering a different question:

### Does the plumbing still work? The hermetic suite

A _hermetic_ test is one that isolates a specific part of the code from external factors, meaning no
database, no LLM, no credentials, creating a well-controlled environment that enables tests without
interference. These tests run very quickly - my hermetic tests run in about a second - meaning they
can run on every commit, and they are basically free. Furthermore, because they isolate small parts
of the environment, they are deterministic.

That last point comes with the tradeoff that the hermetic tests don't tell you how good the output
is, they only verify that everything _around_ the model works - e.g. that the knowledge graph builds
the correct edges, or that one member's substitution doesn't attach to another member.

### What actually happens on each request? Tracing

The hermetic tests say nothing about what a real request did in production, and print statements are
not a reliable way of finding out within a hosted Azure App Service. The solution is to instrument
the pipeline with LangSmith, which traces every run end-to-end: each graph node, each LLM call, the
exact prompt put to the model, the exact response, timings and token counts. When I built [the RAG
system over the clinical nutrition manual]({% post_url 2026-09-09-clinical-nutrition-retrieval %}),
checking that the retrieved context was injected into the prompt was trivial with LangSmith.

I also utilized LangSmith to diagnose a long-tail latency problem, by which I mean, a small number
of requests taking a long time. The traces showed that it wasn't systemic slowness or rate limiting,
just that a handful of single Azure calls took longer than the rest.

### Is the output any good? The eval harness

The last part is possibly the most difficult, which is grading the quality of the non-deterministic
LLM output. My approach was to build a handful of test cases, each a YAML file pairing a recipe and
a family with handling that we know to be correct. Most are curated gold standards which were chosen
to cover the parameter space - allergens, kosher and halal, low-FODMAP, keto etc - and the rest are
regressions. We score on compliance correctness, substitution correctness, and a diagnostic that
counts substitutions that were made without being flagged. Each run returns a score and a detailed
payload rather than just a pass or fail, because with non-deterministic output it's more useful to
know whether the output got better or worse rather than whether it passed some arbitrary threshold.

## Outcome

Amelia now has three layers of checking where it previously had none. The hermetic suite runs before
every deploy, and a failure prevents the deploy. The eval harness runs every night, and on pull
requests that change a prompt or the compliance logic, and compares the scores against a fixed
baseline. Every production request is traced, so when something looks wrong I can determine the
exact input and output from the model.

Each layer has identified problems that the others could not. The hermetic tests are what stopped
one family member's substitutions from attaching to another. The traces helped me to figure out the
origin of slow calls to the model. And the eval cases found gaps in the compliance checker.

There is more work to be done on this topic though, as the evals report a drop in quality but don't
block a merge. The scores vary a little from run to run, so I want to understand that variation
before letting a lower score stop a change.
