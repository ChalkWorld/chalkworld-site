---
layout: post
title: Writing for an LLM reader
date: 2026-12-08
description: Phase 4b and what scoping the Engineer's operating doc surfaced.
---

The last post set up where the build is. This one picks up inside Phase 4, specifically 4b, and tells the story of what went into writing the Engineer's operating doc. I did not go into that work expecting it to take five sessions. I also didn't expect it to surface a new discipline for authoring future ops docs. Both happened, and they are kind of the point of this post.

## Going in uncertain

At the start of 4b I had an idea of what the Engineer needed to know, but not of how its operating doc should be shaped. The Driver's doc has a known quantity to it. There's a canvas, there's geometry vocabulary, there are a handful of operations, and the whole thing distills from two authored source docs into a tight runtime manual. I've been using that distilled QSM (the Driver's Quick Start Module doc) long enough to know what it has to cover.

The Engineer was different. The Engineer sits between the user-facing LLM and the runtime. It doesn't talk to the user. It maintains catalogues, loads module docs when the Driver needs them, bootstraps a canvas from a saved file, and verifies that the canvas, its mirror in Supabase, and whatever context is in flight stay consistent. That alone is a bigger surface than the Driver's. And the Engineer pulls from a bigger pile of authored docs to get it, something like eight distinct sources rather than two. The Engineer has to know some of each.

I called this a stack-of-papers problem early on. The Engineer was being given a messy library and asked to be a good librarian. That framing turned out to matter.

## The deferment path

The first few sessions kept not shipping a draft. Every time I tried to settle on a shape, a question underneath came up that needed to be answered first. That pattern repeated enough that I started trusting it.

One session was a misstep. I ran an authoring pass on autopilot in the Claude app to see how far it could get. The output looked structurally reasonable, but something felt off at the end of it. I'd stepped out of the loop. Of course, this meant that I wasn't reviewing decisions, asking questions, or redirecting any of the work step by step. There was less thinking and reading on my end during the session, which should have been the payoff. Instead it was the problem. When I sat down to verify the output, I realized I couldn't conceptually check the decisions it had made because I hadn't been there for them. A few mistakes would have gotten baked in and lost in the docs, mistakes and misalignments that would come back to bite later. I unwound the session and re-ran it with discussion. Autopilot earns its keep on fully scoped mechanical work. It doesn't earn it on load-bearing scoping, which is where all of the Engineer's doc work lived.

After that, the deferments were deliberate. Each session organically surfaced one thing that reshaped the work. One session tightened the boundary of what counts as a module. Another session caught that a question I kept asking was actually architectural, not procedural. This tightened rules for two different types of working docs that were used in this phase work. Now I have a new methodology for how any future ops doc baseline gets derived from its scoping draft. - Basically ops docs need their own spec sheet.

Five sessions in, the Engineer's shape finally held. Not just its content. Its shape.

## Orchestrator and librarian, not just executor

The thing I underestimated was how much of the Engineer's work is about surfacing the right material to the Driver on demand. Executing activation snippets and bootstrapping a canvas from a saved file are the main roles I named the Engineer for. Those matter, but they are moments. Between them, the Engineer is sitting on a pile of knowledge the Driver draws from, pulling the specific thing the Driver needs at the moment and nothing else.

Modules are one piece of it. Reference libraries are another, bodies of specialized knowledge the Driver will ask for without wanting to carry in context: how to render complex curves, how to construct a dimension line, and how to handle multistep gradients etc. Another piece is surfacing data from stamp catalogues on demand.

Three artifact classes, and three different relationships the Engineer has to each: activate, look up section by section, stay out of the way. Naming them shook the Engineer's doc into focus. It isn't a tool list. It's a division of labor. The Engineer isn't just executing and running bootstraps. It's deciding what fills the Driver's attention at any given moment: what's carried in from the start, what gets pulled on demand, and what the Driver handles alone.

All of this means that the Driver's Op docs need to be updated at some point in Phase 4 so it's aware of what the Engineer is able to do. I'll probably need to squeeze that in between the 4c and 4d subphase work.

## Writing for the reader

Writing for an LLM reader isn't a new concept for CW. Documents have always been load-bearing for how the LLM behaves inside a session. What 4b forced was naming it explicitly as a new document class needed for the agent topology era so the register, structure, and prominence markers are optimized for the condition it gets read under. All future agents added will benefit from this.

The first live smoke test proved it. The Engineer booted, loaded its doc from Supabase, and responded to a role-exercising prompt by citing specific phrasing from the baseline that had only existed since earlier that same evening. It articulated two responsibilities that distinguished its role from the Driver's and cited the module activation protocol by section. The LLM read the doc the way the doc had been written to be read.

## What organically fell out

A new authoring protocol turned out to be the bigger output. It started as a methodology for how an ops doc baseline gets derived from its scoping draft. But as 4b closed out, another layer came into focus: the protocol also needs to set standards for the docs that ops docs reference. If the Engineer is being asked to be a librarian with a messy stack of papers, part of the fix is agreeing on what new papers look like going forward. CMM spec docs, module personas, future reference libraries and stamp catalogues. Each of them will be authored under a convention that keeps the Engineer's job coherent as the library grows.

That wasn't the plan. I went into 4b to write one document. I came out with a protocol for writing the next several, and for how the docs that sit underneath them get standardized too. The pragmatic approach is what produces that, when you let the work show its shape instead of forcing it to match what you walked in with.

## Close

Phase 4b is closed. The Engineer is live, loaded, and reading its doc. Phase 4c is next: wiring the trusted write path through the browser bridge. No LLM reader involved in that one, which will be a nice change of pace. The next post will get into that work, and probably some reflection on how the authoring protocol writeup actually comes together once that work lands.