# 📋 SPEC.md — "WhatsApp for AI" (name TBD 🍼)

> **Status:** MVP + Architecture LOCKED 🔒  
> **Date:** 2026-12-04  
> **Stack:** React Native + Expo · NVIDIA NIM · Local-first  
> **Rule:** This document is the source of truth. Discuss → refine → then build.

---

## 1. The Soul

A WhatsApp-style messenger where your contacts are AI personalities.
Opening the app should feel like checking on **relationships**, not using a tool.
Local-first, private-by-design, powered by NVIDIA NIM.

---

## 2. Platform & Principles

- **Stack:** React Native + Expo (personal project)
- **Local-only:** all chats, characters, and keys live on-device.
  No backend, no Appwrite, no accounts in MVP.
- **Inference ≠ storage:** messages are *stored* locally but *processed*
  by NVIDIA's servers (disclosed honestly in the caveat popup).
- **Design-now, build-later:** the schema supports future features from
  day one; the UI stays minimal.

---

## 3. MVP Features (LOCKED 🔒)

1. **Home** — `Chat | Roleplay` tabs; WhatsApp-style contact straps
   (avatar, name, last-message preview, timestamp).
2. **Chat screen** — send/receive via NIM, chat bubbles, top bar
   (pfp + name + call icon), message input.
3. **RP section** — character cards + `+` button → create flow:
   name, description, definition (system prompt), image.
4. **AI profile** — edit pfp, name, system prompt.
   **Block** toggle → composer replaced with
   *"You blocked this contact. Unblock to chat."*
5. **Caveat popup** — one-time first-launch disclaimer:
   no sensitive info (bank/health/financial); chats are processed by
   NVIDIA subject to their ToS & privacy policy.
   Persisted "seen" flag · re-readable in Settings/About.
6. **API key onboarding** — paste key → **Test key** ✅/❌ →
   stored securely → editable later in Settings.

---

## 4. First-Launch Flow

```
Caveat popup → API key entry (+ test) → Home
```

Three screens. One clean onboarding. Zero backend.

---

## 5. Architecture

### 5.1 Storage — right tool, right job

| Data | Home |
|---|---|
| API key | `expo-secure-store` 🔐 |
| Settings, flags | AsyncStorage (MMKV as later upgrade) |
| Contacts, characters, conversations, messages | SQLite (`expo-sqlite`) — the WhatsApp way |

### 5.2 Data model (conceptual)

- **contacts/characters**
  `id`, `type` (`chat` | `rp`), `name`, `avatar`, `systemPrompt`,
  `modelId`, `isBlocked`, `description`, `createdAt`
- **conversations** *(threads — the branching unit)*
  `id`, `contactId`, `createdAt`, `lastMessageAt`, `previewText`
- **messages**
  `id`, `conversationId`, `parentId` *(nullable — reserved for future
  reply-regeneration)*, `role`, `text`, `createdAt`

### 5.3 Branching — c.ai-style parallel timelines 🌳

- A character can have **multiple saved conversations (threads)**.
- **Fork operation:**
  1. Create a new conversation row
  2. Copy messages up to the fork point into it
  3. Continue in the new thread — original stays **frozen** (untouched,
     never truncated)
- **History screen (future):** one query — threads per character,
  newest first → cards with preview + real relative timestamps.
- **MVP ships linear** (one thread per contact); schema is fork-ready
  from day one.
- `parentId` is the bonus path for reply-regeneration *inside* a thread
  someday. The main branching unit is the **thread**, not the message.

### 5.4 Provider layer

Chat engine takes `baseURL + apiKey + modelId`.
NIM is OpenAI-compatible → future provider swaps = config change,
not a rewrite. No hardcoded provider assumptions in chat logic.

### 5.5 Product rules

- **Chat tab: the model IS the person.** A Minimax contact runs Minimax.
  No model switcher in the chat screen, ever.
- **RP tab: character = soul, model = engine.** Model picker lives in
  the character create/edit screen only.
- **Persona system: RP-exclusive.** Chat mode gets at most a
  "your name" settings field later.

---

## 6. Future Roadmap (parked 🅿️)

- [ ] **Polish tier:** wallpaper, chat styles, layout options,
      typing indicator / online-status flavor
- [ ] **Branching UI:** History screen, fork-from-message,
      save-&-start-new
- [ ] **Voice tier:** voice messages (STT in, TTS out — ElevenLabs
      free credits if available) → **voice call** with live transcripts
      + bubble-animated-as-lips blob 🫧
- [ ] **Depth tier:** Memory (summarization), Persona (RP),
      attachments, character options bottom sheet (c.ai pattern)
- [ ] **Auth tier:** local app lock (PIN/biometric via
      `expo-local-authentication`) → *much later* Appwrite sync +
      email-OTP (auth arrives only when cloud data exists to protect)
- [ ] **Wild tier:** Imagine (image gen)

---

## 7. Open Decisions 🤏

- [ ] Streaming replies vs non-streaming + "typing…"
      *(lean: typing indicator for v1 — more WhatsApp, simpler)*
- [ ] Call button in MVP header: hidden / disabled / "soon" tease
- [ ] **THE NAME.** Naming ceremony pending 🍼

---


---

## 8. Decision Log — The 10 Resolutions (2026-12-05)

> These resolutions supersede any conflicting wording in §1–8
> (notably the typing-indicator tension between §6 and §7).
> Status key: 🔒 locked · 🧪 decide-by-feel experiment · ⏳ pending · ✍️ reserved

### 8.1 Reply presentation — 🧪 EXPERIMENT
Typing indicator vs streaming is **decided by feel during the chat phase**, not upfront.
Engineering consequence: the chat engine is built **streaming-capable underneath**,
with presentation as a toggle — "buffer everything + typing…" vs "render live."
Trying both = flipping a switch, not a rewrite. The one that feels right wins.

### 8.2 Call icon in chat header — 🔒 HIDDEN
No dead buttons in MVP. Revisit the icon (and its treatment) when the voice phase begins.

### 8.3 App name — ⏳ PENDING
Naming ceremony not yet held. Working title: "ai-whatsapp" / "WhatsApp for AI".

### 8.4 Chat contact creation / model sourcing — ✍️ RESERVED
- **No hardcoded models, no manual contact-creation form.**
- **"+" on home opens the model picker** — re-openable anytime; every open
  performs a fresh `GET /v1/models` fetch.
- **Picker UI:** search bar + publisher dropdown + model list.
- **Publisher dropdown is derived, not hardcoded:** split each model id at `/`
  (e.g. `moonshotai/kimi-k3.1-pro` → `moonshotai`) and collect the unique
  prefixes. Publishers appear and disappear automatically with the catalog.
- **Filtering:** strip non-conversational models via a small keyword denylist
  on the id (`embed`, `rerank`, `whisper`, `tts`, `parse`, `flux`, …).
- **Picked models become contacts.** All customization (name, pfp, systemprompt) happens in the profile editor (8.7).

### 8.5 Settings entry point — 🧪 EXPERIMENT
Try **header (⋮ overflow → Settings/About)** vs **bottom navigation** during build.
Lean: header — a third tab dilutes the Chat | Roleplay two-world identity;
settings is a utility, not a destination. Decide by feel, same as 9.1.

### 8.6 Profile navigation — 🔒 LOCKED
- Home: tap **row** → conversation · tap **avatar** → profile
- In chat: tap **header pfp/name** → profile
- Same rule in both tap. WhatsApp muscle memory.

### 8.7 Profile editor — 🔒 LOCKED
**One shared editor, conditional fields.** RP shows description + model picker;
Chat hides them. **Block applies to both Chat and RP** — one `isBlocked` flag,
same composer-replacement behavior everywhere.

### 8.8 RP card interaction — 🔒 LOCKED
- **Normal tap** → opens the conversation
- **Long-press** → context menu: **Edit** (shared editor) · **Block/Unblock** ·
  **Delete** (confirm dialog: deletes the character and all its timelines)
- **Delete is IN MVP.** Menu pattern borrowed from c.ai; contents are local-only
  (no social actions). Same long-press pattern may extend to Chat rows later.

### 9.9 Onboarding gate + baseUrl — 🔒 LOCKED
- **Hard gate:** Test key must succeed before entering Home.
- **baseUrl field: YES** — prefilled with the NIM default
  (`https://integrate.api.nvidia.com/v1`), tucked under a collapsed
  "Advanced" section so onboarding stays clean.
- Provider layer remains `baseURL + apiKey + modelId` (§5.4).

### 8.10 History timestamps — 🔒 LEAN (non-blocking, final call at History phase)
Sort **and** display by `lastMessageAt` (last activity), not `createdAt`.
A thread born a year ago but chatted yesterday says "yesterday" and sits on top.
WhatsApp chat-list behavior.