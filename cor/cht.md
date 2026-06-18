---
name: cor:cht — Chat, Personas, and Routing
id: 019e615f32107e9e9f43c20f672c7e60
description: "Root for chat behavior: how chats are conducted, how routing moves between conversations and stages, how goals stack, how test personas exercise the system."
abstract: The behavioral surface for chats. A chatbot is a configured conversational assistant whose authored script—its topics, conversation flows, ordered stages, prompts, test personas, and training examples—is content it reads from. A chat is one end-user conversation, a distinct piece of content that lives in a memory chosen for that user and accumulates the message history, the current position, and running state. This module covers the vocabulary (chatbot, chat, conversation, stage, routing, test persona), the start-respond-continue lifecycle, the goal stack and the three routing mechanisms that move a chat, and how scripted test personas and training examples are authored to rehearse and improve a chatbot.
abstractOriginHash: 0eb89fed
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: chat behavior — vocabulary, lifecycle, routing engine, personas"
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
---

# cor:cht — Chat, Personas, and Routing

The behavioral surface for chats: how an end-user conversation with a chatbot is conducted from first message to last — how it starts, how the chatbot's responses are driven, how the conversation moves between topics and steps, how side-goals stack up and unwind, and how scripted test callers exercise the same machinery before real users do.

## Vocabulary

- **Chatbot** — a configured conversational assistant: a persona, a set of tools it can call, prompts, and a structured script of what it can talk about. That script (its topics, conversation flows, prompts, test personas, and training examples) is authored content the chatbot owns and reads from.
- **Chat** — one end-user conversation with a chatbot. It is a distinct piece of content that lives in a memory chosen for that user, and it accumulates the message history, the conversation's current position, and its running state.
- **Conversation** — a top-level unit of the chatbot's script: a coherent topic or flow (onboarding, booking, support) the chat can be routed into.
- **Stage** — an ordered step *within* a conversation. A chat is always sitting at one stage of one conversation; advancing the dialogue moves it from stage to stage.
- **Routing** — the act of moving a chat between conversations and stages in response to what the user says, where the chatbot decides to go next, or rules that fire when a step completes.
- **Persona** — here, a **test persona**: a scripted caller used to dry-run a chatbot. Not a runtime user identity.

## Features

- **[010 Concepts & relationships](hrn:node:hadronmemory.com::specs::cor:cht:010)** — the chat as a piece of content versus the session that merely attributes work to it; how a chat, the chatbot's authored script, the App, and the memories it touches relate.
- **[020 Lifecycle](hrn:node:hadronmemory.com::specs::cor:cht:020)** — the start → respond → continue protocol that conducts a chat turn by turn, and how a chat is pinned to a frozen copy of the chatbot's script so mid-conversation edits don't change the dialogue underneath a live caller.
- **[030 Conversation engine](hrn:node:hadronmemory.com::specs::cor:cht:030)** — the goal stack that remembers what the chat is trying to accomplish, and the three independent ways a chat is routed.
- **[040 Authoring & testing](hrn:node:hadronmemory.com::specs::cor:cht:040)** — scripted test personas that rehearse a chatbot, and the training examples collected to teach routing.

