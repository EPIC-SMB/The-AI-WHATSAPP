# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current repository state

This is a personal **React Native + Expo** project with the working title **“ai-whatsapp” / “WhatsApp for AI”**. The product is a WhatsApp-style messenger whose contacts are AI personalities.

As of 2026-12-05, the repository is documentation-only: there is no application scaffold, package manifest, source code, or test setup. Phase 1 has not started. At the time of writing, application implementation still awaits the user's explicit **GO**; creating this document does not authorize scaffolding.

There are therefore **no verified install, run, build, lint, or test commands yet**. Do not invent commands or claim checks were run. Add the real commands here when the project scaffold and tooling exist.

## Source of truth and required context

1. **`project-context/specs.md` is the primary blueprint.** Its Section 8 resolutions supersede conflicting earlier wording.
2. `project-context/the-project-discussion-with-qwen.md` explains the reasoning and evolving ideas. It is background, not permission to restore superseded decisions.
3. Images under `project-context/refrence-images/` explain layout and interaction patterns. They are illustrative, not a feature checklist.
4. The clarifications in this file resolve two known wording problems left in Section 8:
   - The word `model` in §8.4's Chat customization sentence is a typo. A Chat contact's model is selected when the contact is added and cannot subsequently be changed.
   - Confusing `tabs`/`press` wording around §8.6 does not override the specific RP card gestures in §8.8. “Tap” and “press” describe interactions, not additional navigation tabs.

Never resurrect the removed email-OTP login or the discarded message-arrow branching UI. No login, accounts, backend, Appwrite, or cloud chat storage belongs in MVP.

## Product soul and boundaries

The app should feel like checking on **relationships**, not operating an AI utility. Protect the familiar messenger framing: contact rows, avatars, last-message previews, timestamps, bubbles, profiles, blocking, and a simple composer.

Core principles:

- **Local-first:** chats, characters, settings, and credentials live on-device.
- **Storage is not inference:** messages are stored locally but processed by NVIDIA's servers. The first-launch caveat must disclose this honestly and warn against sharing sensitive bank, health, or financial information.
- **Design now, build later:** the initial schema must support future conversation threads without exposing future UI in MVP.
- **Minimal scope:** build phase by phase, with the core chat loop first. Do not pull roadmap features into MVP without explicit user direction.

## Locked MVP behavior

### Onboarding and settings

- First-launch flow: **caveat popup → API key/baseURL entry → successful Test key → Home**.
- Testing the key is a **hard gate**: the user cannot enter Home until it succeeds.
- Store the API key with `expo-secure-store`, and persist the caveat-seen flag and settings in AsyncStorage.
- Pre-fill baseURL with `https://integrate.api.nvidia.com/v1` inside a collapsed **Advanced** section.
- Settings must allow later API-key editing and re-reading the caveat in Settings/About.
- Settings placement is an experiment: compare header `⋮` overflow with bottom navigation. Lean toward header overflow so Chat and Roleplay remain the only primary worlds.

### Home and conversations

- Home has **Chat | Roleplay** tabs.
- Chat contact straps show avatar, name, last-message preview, and timestamp.
- Conversations support sending/receiving through the configured provider, chat bubbles, and a message composer.
- The **call icon is hidden in MVP**. Do not show a disabled or nonfunctional call button.
- The chat engine must be streaming-capable internally, with switchable presentation:
  1. Buffer the full reply and show `typing…`.
  2. Render the response live.
- Choose between those presentations by feel during the chat phase; the final choice is not locked yet.

### Chat contacts and model selection

- There is no manual Chat-contact creation form and no hardcoded model catalog.
- The Chat-side `+` opens a model picker. The RP-side `+` retains its separate character-creation purpose.
- Every model-picker opening performs a fresh `GET /v1/models` request using the configured provider.
- Picker UI: search bar, publisher dropdown, and model list.
- Derive publishers dynamically by splitting model IDs at `/` and collecting unique prefixes. Do not hardcode publisher lists or assume the API provides the website's logos and friendly names.
- Filter out obviously non-conversational models with a small ID-keyword denylist such as `embed`, `rerank`, `whisper`, `tts`, `parse`, and `flux`.
- Selecting a model creates a Chat contact.
- **The Chat model is fixed after contact creation.** There is no model switcher in a Chat conversation or Chat profile. Editable Chat profile fields are name, avatar, and system prompt.
- In Chat, **the model is the person**: a contact created from Minimax remains Minimax underneath.

### Roleplay

- RP Home displays image-forward character cards and a `+` creation flow.
- Character creation includes name, description, definition/system prompt, image, and model selection.
- In RP, **the character is the soul and the model is the engine**. Model selection is RP-exclusive and lives only in character create/edit.
- The future persona system is also **RP-exclusive**. Chat may someday get a simple “your name” setting, not the persona system.
- RP uses the same local conversation and blocking behavior as Chat.

### Profiles, blocking, gestures, and deletion

- Use one shared profile editor with conditional fields:
  - Chat: avatar, name, system prompt.
  - RP: those fields plus description and model picker.
- Block applies to both Chat and RP through the same `isBlocked` state.
- While blocked, replace the composer with: **“You blocked this contact. Unblock to chat.”**
- Chat Home gestures: press the row to open the conversation; press the avatar to open the profile.
- Inside a conversation: press the header avatar/name to open the profile.
- RP card gestures:
  - Normal press opens the conversation.
  - Long-press opens a local context menu with **Edit**, **Block/Unblock**, and **Delete**.
- **RP deletion is in MVP.** Require confirmation and delete the character and all its timelines/messages. The c.ai reference supplies the menu pattern only; do not add social actions such as Like, Report, creator profiles, or Not Interested.
- Extending the same long-press pattern to Chat rows is a possible later enhancement, not an MVP requirement.

## Planned architecture (not implemented yet)

### Storage

| Data | Planned home |
|---|---|
| API key | `expo-secure-store` |
| Settings and flags | AsyncStorage; MMKV is a possible later upgrade |
| Contacts, characters, conversations, messages | SQLite through `expo-sqlite` |

### Provider boundary

The chat engine takes **`baseURL + apiKey + modelId`**. NIM is OpenAI-compatible, so future provider changes should be configuration changes rather than rewrites. Keep provider assumptions out of the core chat logic, but do not add a general provider-switcher UI to MVP.

The NVIDIA catalog screenshot is a visual/filtering reference, not an API schema. Do not assume `GET /v1/models` returns website descriptions, logos, publisher counts, capability chips, popularity, or “Free Endpoint” labels.

### Conceptual data model

- **Contacts/characters:** `id`, `type` (`chat` | `rp`), `name`, `avatar`, `systemPrompt`, `modelId`, `isBlocked`, `description`, `createdAt`.
- **Conversations/threads:** `id`, `contactId`, `createdAt`, `lastMessageAt`, `previewText`.
- **Messages:** `id`, `conversationId`, nullable `parentId`, `role`, `text`, `createdAt`.

MVP ships **linear conversations with one thread per contact**, while the schema permits multiple conversations per contact from day one.

### Future thread branching

The primary branching unit is the **conversation/thread**, not the message:

1. Create a new conversation row.
2. Copy messages through the selected fork point into it.
3. Continue in the new thread.
4. Leave the original completely untouched, including messages after the fork point. “Frozen” never means truncated.

The future History UI queries a character's threads newest-first and displays preview cards with real relative activity timestamps. Current lean: sort and display by `lastMessageAt`, not `createdAt`; make the final call during the History phase.

Nullable `parentId` is reserved for possible reply-regeneration within a thread. It is not a reason to build message-sibling arrows or a branching UI in MVP.

## Parked roadmap — not MVP

- **Polish:** wallpaper, chat styles, layout options, and online-status flavor.
- **Branching UI:** History, fork-from-message, and save-and-start-new.
- **Voice:** voice messages through STT/TTS, then voice calls with live transcripts and an animated speaking bubble/blob.
- **Depth:** memory/summarization, RP personas, attachments, and the broad c.ai-style character options sheet.
- **Auth:** local PIN/biometric lock first; Appwrite sync and email OTP only much later if cloud data exists to protect.
- **Wild tier:** Imagine/image generation.

The final app name is still pending; use the working title without inventing a brand.

## Reference-image map

- `the-app-sketch/image1.jpg`: overall concept. Its login is superseded; its call screen is future work.
- `the-app-sketch/image2.jpg`: Home tabs and contact rows.
- `the-app-sketch/image3.jpg`: AI profile and Block concept.
- `the-app-sketch/image4.jpg`: RP character card and `+`.
- `the-app-sketch/image5.jpg`: chat layout and future call concept; the MVP call icon is now hidden.
- `c.ai-reference/c.ai-image1.jpg`: future broad character options sheet.
- `c.ai-reference/c.ai-image2.jpg`: future thread History cards and relative timestamps.
- `c.ai-reference/c.ai-image3.jpg`: current MVP reference for a grouped long-press bottom-sheet menu and destructive-action treatment.
- `nvidia-nim/nvidia-nim.png`: model catalog, publisher filtering, and why non-conversational models need filtering.

## Working approach

For programming, debugging, and technical design tasks, follow `.claude/skills/structured-problem-solving/SKILL.md`: provide concise visible records for understanding, manual reasoning, pseudocode, minimal implementation, systematic debugging, and evidence-based optimization—in that order. Do not force that framework onto non-coding discussion.

Keep implementation within the locked scope, distinguish planned architecture from existing code, and report validation honestly. When scope or the spec changes, update this file rather than allowing contradictory project instructions to accumulate.
