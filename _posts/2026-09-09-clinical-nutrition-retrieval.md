---
layout: post
title: "Retrieval over a 3,500-Page Clinical Nutrition Reference"
date: 2026-09-09
categories: data-science
author: Jack Birkin
wip: false
---

## The problem

As I discussed in [this article]({% post_url 2026-09-09-amelia-recipe-adaptation %}), dietitians
using the Famēlia app can work with an AI model, cleverly named Amelia, to streamline recipe
modifications for their patients. I explained how Amelia can ingest a recipe and a collection of
dietary restrictions to propose a compliant recipe for each family member. But Amelia also includes
a chatbot functionality that the dietitian can use to interact with the changes. For example, they
might ask "why did you choose to replace chicken with tofu?", and Amelia will explain the logic
behind the choice.

But there is a limitation to this feature. The answers that Amelia provides come from the language
model's own training. That works fine for simple cooking questions, but for clinical nutrition
guidance it is insufficient, despite the fact that the model knows a lot about clinical nutrition.
The problem is that the model can't tell _which parts_ it knows - the model is essentially a black
box, and the dietitian can't trivially work out _where_ the model pulled the knowledge from. The
model may even invent a plausible-sounding threshold that is not grounded in fact. Such a
plausible-but-incorrect answer would be delivered with as much confidence as the correct answer.

What the dietitian really needs from the software is an answer based on the reference material that
they already trust, so that they can leverage their expertise quickly and effectively to provide the
patient with strong guidance. In our case, the reference is the Academy of Nutrition and Dietetics'
**Nutrition Care Manual**: 3,546 pages in the master volume, a 171-page companion diet manual, and
175 patient handouts. This is simply too large to hand to an LLM - it's roughly 1.5 million tokens -
more than most models can take in at once. The solution is not to "make the chatbot smarter", but to
ensure that its answers are grounded in the specific passage of the manual that addresses it, and
when it cannot answer, it should not pretend that it can. Otherwise, there could be real
consequences for people's health.

## Approach

The solution is to build a retrieval-augmented generation (RAG) system. In simple terms, this means
splitting the manual into "chunks", creating an embedding that turns the chunks into mathematical
vectors, and then whenever a question is asked, retrieve a chunk based on vector similarity to the
question. Some interesting decisions in how to build this system were as follows:

**Ingestion that preserves tables.** I used a straightforward PDF text reader for my first pass at
extracting the manual, and the prose came out well. The problem was that tables were not parsed
properly, an issue because clinical references are dense with tables. This could be something like
lab-value thresholds, comparative standards across patient populations, diagnostic criteria by
nutrient. A naive extractor flattens the table into a string of numbers, which destroys the
row-and-column relationship. I fixed this by moving extraction to `pdfplumber` which can detect
ruled table structure and allow me to render each table back out as Markdown.

**Chunking that follows the document's own structure.** The common default is to slice text into
fixed-size windows with some overlap. I didn't need to do this though, as both PDFs ship with native
outlines encoded with a dot-prefix convention that makes depth recoverable. For example,
`......Sickle Cell Disease` is depth 2. So chunk entries are sections that the manual's authors
delimited themselves.

**Embeddings.** I used an embedding model, already deployed on the stack for other work. One
consideration was that the model natively emits 3,072 dimensions, but pgvector's HNSW index caps at
2,000, so I truncated to **1,024 dimensions**. The model is explicitly trained to degrade gracefully
under this kind of truncation, meaning that the quality cost is small.

**Storage and search in Postgres.** The Famēlia app already runs on Supabase, so the vectors live in
a table with an HNSW cosine index next to the application data. There's just one wrinkle between
PostgREST and pgvector. The client can't express the `<=>` distance operator through ordinary table
filters, so the similarity search has to go through a SQL function. The actual ranking happens in a
Postgres RPC which takes a query embedding and a result count, and returns ranked chunks. A function
on the Python side embeds the incoming query with the same model and dimension count used at
ingestion, calls the RPC, and returns the ranked results.

## Outcome

The dietitian chat endpoint now retrieves before it answers. Each incoming message is embedded and
matched against the manual, then the top four chunks are injected into the system prompt as
grounding material for when the model is called. The difference can be seen in what the answers are
made up of. Something you could ask the model is "what is the sodium target for a post-bariatric
patient?" - and previously the model would produce a plausible number from its own recall. Now it is
given the Bariatric Surgery section of the manual before it answers, which is where the dietitian
would have looked themselves. The reply doesn't cite that section yet, so the source isn't shown to
the dietitian.

Being careful about the strength of that claim - a model with reasonable recall will usually produce
a plausible result with or without retrieval. I specifically verified that this was working through
a [LangSmith trace]({% post_url 2026-09-09-testing-and-observability %}) for a live in-app request,
confirming that the system prompt actually contained the Bariatric Surgery chunk.
