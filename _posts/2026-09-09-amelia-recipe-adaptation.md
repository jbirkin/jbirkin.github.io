---
layout: post
title: "Per-Member Recipe Adaptation over a Knowledge Graph"
date: 2026-09-09
categories: data-science
author: Jack Birkin
wip: false
---

## The problem

In February 2026 I was given the opportunity to join Famēlia, a digital health startup, as an AI
Engineer. Famēlia is an app designed to connect families with varying dietary needs with registered
dietitians and help them have confidence in their diet. The app itself is supported by an AI model
named Amelia. Amelia acts as a chatbot to make creating and logging recipes easy for patients, but
more substantially, it was created to streamline the process of modifying recipes for the dietitian.
Given a recipe and a list of dietary requirements, Amelia should be able to suggest a modified
recipe.

However, when I joined the team, Amelia was only set up to provide a single recipe for the whole
family. It was not able to make alternate suggestions for different family members. For example, if
one family member is vegetarian, the pipeline would produce a meat-free recipe for everyone, even if
a different individual is trying to gain muscle and eat a high-protein diet. The problem was coming
up with a way to take into account everyone's preferences and create coherent recipe variants in a
computationally efficient manner.

## Approach

I chose to follow a knowledge-graph based approach. There are various interconnected entities that
make up the recipe substitution problem: individuals, ingredients, recipe steps, dietary
restrictions, conflicts etc., and a knowledge graph is a natural way to connect and operate on these
entities. Such graphs are made of two component types. The first are **nodes**, representing the
entities themselves, and the second are **edges**, which connect the nodes.

There are five node types: the steps of the recipe, the original ingredients, the substitute
ingredients, the family members (identified by an anonymous ID), and the dietary restrictions.

The edges are a bit more complicated. Some describe the recipe itself, recording which step directly
precedes another and which ingredients each step uses, with an LLM call to assign the latter. Others
link each family member to their dietary restrictions, and each original ingredient to any
restrictions that it violates. Where an ingredient needs to be replaced, another edge connects it to
its substitute. Finally, each member is connected to the ingredients that they actually eat in their
variant of the recipe.

<figure class="figure figure-asis">
  <img src="/images/kg_example.png" alt="Knowledge Graph example">
  <figcaption>A simple example illustrating the knowledge graph flow.
  </figcaption>
</figure>

## Outcome

The new knowledge graph version of Amelia is built into the production app, and now produces
individual recipe variants for every unique set of restrictions within a family. So if a family of
two has one vegan and one person with no restrictions, Amelia will generate a vegan-friendly recipe
alongside the original. If the dietitian wishes, and the vegan-friendly recipe is suitable for the
other family member, Amelia gives them the option to extend it to both members. I considered this
kind of flexibility very important when working on the app, and it is part of the ongoing
relationship between the dietitian and their patients to develop an understanding about their
preferences.
