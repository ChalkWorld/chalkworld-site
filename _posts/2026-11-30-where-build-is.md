---
layout: post
title: Where the build is
date: 2026-11-30
description: How CW worked before. The three-agent runtime that replaced it, and the phases underneath.
---

The first post I wrote was about why Chalk World exists and the frame it's built around. This one is about where the build actually is. The posts that follow are going to be progress entries on the work in flight, and this post sets the stage so future readers have some context about the groundwork so far.

## How it worked before

The first versions of CW I built started out simple. The canvas is a standalone HTML file that runs locally in the user's browser. The LLM is whatever web based chat window the user prefers: Claude, ChatGPT, Gemini. The operational docs (markdown files) are loaded at session start and tell the LLM everything it needs to know about what CW is and how to use it. From there, the loop is direct. When either the user or the LLM decides that geometry is to be added, the LLM writes a simple JavaScript snippet. The user copy/pastes the snippet into the canvas terminal. Objects render. Turn by turn the user visually validates what shows up on the canvas.

The LLM keeps track of what's on the canvas through session context alone. If the LLM wants to know where an object sits, it pulls from its own session memory. Top Claude models and Gemini Pro have large context windows and have no trouble keeping track of over 100 geometries over an extended session. The problem becomes session length: once the context fills, the LLM begins to falter under the weight.

This setup has been enough to prove out the concepts. A human and an LLM can share a visual medium and reason over it together. The canvas serves as ground truth for geometric facts the LLM would otherwise drift from. The documents carry the reasoning. That has all held up in use.

## Why modules?

The core mechanic alone was never the endgame. Pure geometry on a canvas isn't very useful.

My initial idea was to fork Chalk World into different builds tailored to specific domains like games and landscaping. This got scrapped as it really wasn't a viable path.

The smarter way to do this is to specialize through an application layer: modules. Landscape design was always the real target. It was a yard-planning problem that got me started on building CW in the first place. But Landscape is a big module with domain related specifics: Dimensioning, heuristics for spacing, plant and regional knowledge. A smaller test case was needed to validate the module pattern first.

Tic-Tac-Toe could already be played in CW with just the core docs. A user could ask the LLM for a board and some pieces and get a game going. But there was no consistent way to get it to render the same way every time, and the work to figure out the rules, the board layout, and turn tracking was left entirely to the LLM.

So I decided to build Tic-Tac-Toe as a module. Minimum viable, rules everyone knows, scope obvious. Building even that surfaced what a module actually needs on top of the base canvas. An activation snippet to configure the board at start. Documentation of the game's rules. Win-condition logic. A persona for the LLM to step into so it plays as a game master rather than a geometry authoring tool. All of that gets layered into the LLM's context on top of the base operational docs.

## Where that model hit its ceilings

The ceilings aren't about the chat platform. They're about asking one LLM to do too many jobs at once.

The LLM was reasoning about the user and authoring geometry and bootstrapping the runtime and loading docs and tracking state and managing module domain knowledge, all in the same context window. Module activation snippets grew to the point that some were swallowing a large chunk of the context budget before the module had done anything useful. The LLM was acting as a UI engineer and a conversation partner and a session kernel at the same time.

One of the first improvements I made on the plumbing side was adding a Supabase bridge, originally just to eliminate the copy/paste step. The idea was simple: give the LLM a way to push snippets to the canvas directly instead of handing them off through the user. Each LLM platform had its own way of connecting to Supabase or none at all, and there was friction. MCP needed confirmation for every tool call. ChatGPT Actions needed user approval per read and per write. The query-reason-act loop that CW's next layer of work needed (chained SQL queries, memory-map traversal, autonomous game turns) was not going to happen through gates that asked for permission every step.

The real fix was not a better chat platform. It was splitting the job.

## A first direction, moved on from

My first swing at a new runtime was Open WebUI, self-hosted on Railway in April. It solved the confirmation-gate problem. But OWUI is a chat-UI-with-tools pattern, and CW needed something else: structured orchestration between multiple agents with defined roles and handoff protocols. OWUI couldn't shape that. The project moved on.

## The new runtime

The current stack is four pieces, each with a defined job.

**Supabase** is the state layer. A first table is used as the message bus between the LLM and the canvas. A second table mirrors what's on the canvas so the LLM can query it without carrying it. Supabase Storage holds the runtime markdown files. Everything that outlives a single message lives here, and it's LLM-agnostic by design.

**Railway** is the hosting target for the Python runtime. One deploy surface.

**Chainlit** is the user-facing chat UI. Model-agnostic, so the user can swap Claude for Gemini or GPT with a dropdown. Thin by design. The interesting work is not in the UI.

**LangGraph** is the agent orchestration framework. It handles the multi-agent topology, the tool calls, the structured protocol between agents. This is where the new architecture actually lives.

The Chainlit + LangGraph combination replaced the single-LLM-session-and-canvas model. Internally I refer to it as CG (Chain Graph). The acronym rarely matters outside the project.

The canvas itself also got refactored. What used to be a single 4,000-line HTML file is now a source tree of smaller files organized by concern, with a build script that concatenates them into the deployed canvas. Canvas tools are now decoupled from the logic happening in the render area.

## The realization - a three-agent model

With the runtime in place, the LLM's single-job overload becomes solvable! CW's current architecture has three agents in a session, each with a scoped role.

**The Driver** is the LLM the user talks to. It reasons about user requests in the context of the canvas, authors snippets for new geometry, and calls spatial queries against the mirror when the geometry question is one the canvas can answer better than the LLM's memory. The Driver is the only voice the user hears. Persona prompting is tied to the module that's loaded.

**The Engineer** is also an LLM, but never user-facing. It handles the session infrastructure. As the runtime fills in, the Engineer will load module activation snippets to preconfigure a canvas, manage smart layers (a mechanism for focusing the Driver's attention on one spatial zone at a time), and rehydrate a canvas from a saved file when a user reopens one. The point is to take load off the Driver. The Driver should be reasoning about the user and the canvas, not bootstrapping the session.

**The Bouncer** is not an LLM. It's deterministic browser code that sits in the write path and validates snippets against the canvas schema before they land. Malformed geometry, bad tags, references to layers that don't exist: the Bouncer catches them and sends a structured rejection back through the message bus. The LLMs do interpretation. The Bouncer does enforcement. Different jobs, different agents.

This is the shape as of today. More agents are planned - Domain specialists inside large modules can provide the Driver contextual information on demand and Memory-map agents have their own track. Right now the Driver / Engineer / Bouncer trio is the current floor.

## Where the build is

The runtime shift above is not one refactor. It's several, loosely sequenced as phases.

**Foundation** (Phases 1 and 2, shipped). The CG runtime went live on Railway with Claude, Gemini, and GPT connected. The Supabase schema was designed, migrated, and validated. The Driver's operational doc was simplified and rewritten. The full manuals were distilled into a lighter version scoped to what the Driver actually needs at runtime. The heavy originals stay available as reference; the lighter version is what the Driver loads at session start.

**Bridge and persistence** (Phase 3, closed November 17). The gap between the browser canvas and the Supabase state mirror got closed. Three sub-phases: delta writes from the browser to the mirror, layer schema synchronization between the canvas and the mirror, and the Bouncer's layer and subtype validation pass. End to end, an LLM-authored snippet goes through the Bouncer, lands on the canvas, and the mirror row appears in Supabase with the right tags. The persistence loop closes.

**Agent topology** (Phase 4, active now). The Engineer gets wired in, and the save file format added. The forcing module for this phase is a minimum-viable Tic-Tac-Toe: not a game to play, but a scaffold small enough that each sub-phase can be shipped and tested against something real. Nine sub-phases, ending at a game of TTT that's playable in-session from first X to win detection.

**Validation** (Phase 5). The first end-to-end test. Can the Driver and Engineer together run a module from bootstrap through a game to a save, close the browser, reopen the saved file, resume the game, and finish it. If that test passes, the architecture works as designed.

**Evolution** (Phases 6 and 7). Reskin the UI. Build Landscape, the first large domain module. Build out the Chalk Memory Map, the memory layer that lets context survive across sessions, and that can be saved to file.

## Close

The next posts get into Phase 4 piece by piece, as I work through it. The Engineer gets wired in and the save format gets scoped, specced and implemented into the canvas.