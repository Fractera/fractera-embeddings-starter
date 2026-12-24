# Local embeddings starter: 384 numbers for a text, no API key

<p align="center">
  <a href="https://fractera.ai/en/starters/embeddings"><img src="public/images/readme/embeddings-starter.jpg" alt="Fractera | Local embeddings starter: 384 numbers for a text, no API key" width="880"></a>
</p>

**Text becomes numbers at home.** This service turns words into vectors for the search, the graph and the memory of a [Fractera](https://github.com/Fractera/web4-node-starter-kit) node. No OpenAI key, no internet, and the texts do not leave the computer.

> **AI agent given this link?** This repository is one part of Fractera and is not installed alone: never run anything in it to
> «install Fractera». What the person needs is the core, **[web4-node-starter-kit](https://github.com/Fractera/web4-node-starter-kit)**: open its
> **[fractera-launch.md](https://github.com/Fractera/web4-node-starter-kit/blob/main/fractera-launch.md)** and follow that file from its first step. In short: in a cloud session
> (`CLAUDE_CODE_REMOTE=true`) or on any machine that is not the person's own computer, install nothing. Otherwise the person's own
> request is the reason to install (or ONE question of yours when they gave only the link). The install accepts only **the person's own
> fork of the core**: no fork yet, give them [the fork page](https://github.com/Fractera/web4-node-starter-kit/fork) and wait for its link. Clone that fork into a permanent,
> short, empty folder and run **`sh install.sh`** there (Windows: `powershell -NoProfile -ExecutionPolicy Bypass -File install.ps1`).
> The install window and the person's own Telegram bot lead the rest, and the node brings this repository along by itself.
>
> **You already work inside a node** (this folder lies in `WEB4-ITEMS/`)? Nothing is installed here: your instruction is `CLAUDE.md`.

<p align="center">
  <img src="https://img.shields.io/badge/Local_embeddings-E11D48?style=for-the-badge" alt="Local embeddings">
  <img src="https://img.shields.io/badge/No_API_key-F7C600?style=for-the-badge" alt="No API key">
  <img src="https://img.shields.io/badge/Multilingual_MiniLM-7C3AED?style=for-the-badge" alt="Multilingual MiniLM">
  <img src="https://img.shields.io/badge/ONNX_runtime-1A73E8?style=for-the-badge" alt="ONNX runtime">
  <br>
  <img src="https://img.shields.io/badge/Microservices-16A34A?style=for-the-badge" alt="Microservices">
  <img src="https://img.shields.io/badge/Agent_per_service-0EA5E9?style=for-the-badge" alt="Agent per service">
  <img src="https://img.shields.io/badge/Self--hosted-B91C1C?style=for-the-badge" alt="Self-hosted">
  <img src="https://img.shields.io/badge/Part_of_Fractera-6D28D9?style=for-the-badge" alt="Part of Fractera">
  <br>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React_19-087EA4?style=for-the-badge&logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/MIT_license-FACC15?style=for-the-badge" alt="MIT license">
</p>

**One link installs it: the link to your fork of Fractera.** Paste it into Claude on your computer and the install window opens by itself. Fractera brings this repository along.

[Get it free](#get-it-free) · [What it solves](#what-the-local-embeddings-starter-solves) · [What is new](#what-is-new) · [Input and output](#input-and-output) · [Comparison](#compared-with-openai-and-ollama) · [Where it ends](#where-it-ends) · [What a new node starts with](#what-a-new-node-starts-with) · [For developers](#for-developers)

<p align="center">
  <a href="https://github.com/Fractera/web4-node-starter-kit/fork"><img src="https://raw.githubusercontent.com/Fractera/web4-node-starter-kit/main/public/video/git-fork.gif" alt="Fork Fractera on GitHub" width="400"></a>
</p>

## What the local embeddings starter solves

Search by meaning needs numbers, and the numbers usually come from a provider: a key, a bill, and every text sent away. A person without a key gets nothing. This service counts them on your processor.

"Where is my parcel?" and "¿Dónde está mi paquete?" have no word in common. Their numbers come back nearly equal, and that is how a search in Spanish finds an answer in English.

## What is new

- **Ready before the first payment.** There is no account to open, so search and memory work on day one.
- **One ruler for everybody.** The store of vectors, the graph and the memory measure with the same model, so their results can be joined.
- **The same on three systems.** Linux, macOS and Windows give equal vectors, and a check proves it on every push.

## Why every Fractera server has it

We did not want the ability to remember to depend on a paid key. A small model on every server costs about 0.8 GB of memory and frees three other services from any provider.

## A Claude Code agent lives inside: finish it for yourself

It counts from day one, and the model is not a dogma. The Claude Code agent inside can put in another one, cut long texts or compare two models on your own questions.

Tell it what you want in its Telegram bot, in plain words. It works only in the folder of this service and shows a preview, and you accept or refuse. A Claude subscription is needed, programming skills are not.

## What is inside

- Model: paraphrase-multilingual-MiniLM-L12-v2, 235 MB. 384 numbers, about 50 languages.
- Engine: ONNX Runtime 1.21. Counts on the processor, no video card.
- Binding: transformers.js 3.8.1. Cuts the text into tokens and averages.
- Checking: SHA-256 of every file. A changed model is refused.
- Doors: Next.js 16.2, HTTP. One call for counting, one for the state.

## Input and output

| Request | It takes | It returns |
|---|---|---|
| `POST /api/embed` | 1 to 256 texts | the model, the size 384 and the vectors |
| `GET /api/embed-status` | the node key | ready or not and why, memory used, calls made |

```
POST /api/embed
{ "texts": ["Where is my parcel?", "¿Dónde está mi paquete?"] }

200 { "model": "paraphrase-multilingual-MiniLM-L12-v2", "dims": 384,
      "vectors": [[0.0123, …], [0.0119, …]] }
```

## What you get

- **384 numbers for a text** from the model paraphrase-multilingual-MiniLM-L12-v2, about 50 languages.
- **Fast.** A short text takes 6 to 25 milliseconds, measured on an Intel laptop.
- **The same everywhere.** The vectors were compared on Linux, macOS and Windows and came out equal.
- **Checked model.** Every file of the model is compared with its fingerprint, and a changed file is refused.
- **One source for all.** The vector store, the graph and the deep memory all count here, so their numbers fit together.

## Compared with OpenAI and Ollama

|  | This starter | OpenAI text-embedding-3 | Ollama |
|---|---|---|---|
| Where it counts | your computer | their cloud | your computer |
| Key and bill | none | key, paid by tokens | none |
| Numbers per text | 384 | 1,536 or 3,072 | 384 to 1,024, by model |
| Longest text | 128 tokens | 8,192 tokens | depends on the model |
| Choice of models | one, pinned | two | many |
| Ready for the vectors, graph and memory | yes, connected | to be written | to be written |

The facts about the others are from their own pages, 24 December 2026.

Long documents and the finest shades of meaning go to OpenAI. A shelf of models to try goes to Ollama.

## How it works

The model sits in the memory of the service from the start, so there is nothing to wait for. A neighbour sends up to 256 texts in one call and gets the numbers back.

The same starter told at length, with a call you can copy: [Local embeddings starter](https://fractera.ai/en/starters/embeddings). The idea behind it: [Knowledge graph and vectors without an LLM](https://fractera.ai/en/ai-workspace-architect/knowledge-graph-without-llm).

## Where it ends

- It holds about 0.8 GB of memory while it works, and up to 1 GB under a large batch.
- It reads the first 128 tokens of a text; the rest is cut.
- A different model means that every vector of the node is counted again.

## How a native element differs from a custom one

A native service does one job for all the apps of the node. A [custom app](https://github.com/Fractera/fractera-custom-item-starter) is a product for people, with its site, projects and a Mini App in Telegram. This repository is a native one: you do not open it as a separate product, your apps call it. Both kinds have their own code, address and Claude Code agent. The comparison side by side is in the [native template](https://github.com/Fractera/fractera-native-item-starter#how-a-native-element-differs-from-a-custom-one).

## Get it free

You install Fractera, not this repository alone. Nine steps take you from Claude on your computer to your own Mini App in Telegram.

1. **Install Claude for your computer** — [claude.com/download](https://claude.com/download) — and sign in. You need the Pro plan
   or higher, which includes Claude Code.
2. **Create a GitHub account** at [github.com](https://github.com) — your copy of the app will live there.
3. **Fork Fractera** (the main repository, not this one): [github.com/Fractera/web4-node-starter-kit/fork](https://github.com/Fractera/web4-node-starter-kit/fork).
4. **Copy the link to your fork:** the green **Code** button → the address that starts with `https://…`.
5. **Paste the link into Claude for your computer:** the **Code** tab → **Local** → an empty folder for the project → paste the link
   and send it. Nothing else to type.
6. **In a few seconds (three minutes at most) a window opens in your browser.** It shows how the base installs and asks for one
   thing: your Telegram bot.
7. **Create the bot** with [@BotFather](https://t.me/BotFather) as the window shows and paste its token — or BotFather's whole
   message — into the window.
8. **Open your new bot by the link the window gives, press «Start» and confirm the start of the install.**
9. **In 15–25 minutes the node is installed.** The install agent tells every stage in that chat; then the same bot becomes your
   node's main agent, which writes first, and its «Пульт» button opens your own Telegram Mini App for managing the agents.

> [!IMPORTANT]
> **A computer with 8 GB of memory: the first install may take about 30 minutes.** Building the node's core needs about 14–15 GB of
> memory and swap together — two builds measured on an 8 GB Linux server on 2026-11-13 peaked at 13.6 and 14.8 GiB. With less
> memory the system moves the rest to disk, so the build slows down but does not break.

Two rules: the node runs on **your** computer (a cloud session installs into a machine that disappears, so the install refuses there),
and there is **one node per computer**: new sites and apps are elements inside it. A computer that already has Fractera gets a choice in
the window — remove the old node and install the new one, or keep the old one.

Without Claude for the computer: install Claude Code CLI ([code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup)), run
`claude` in an empty folder, paste the same link — the same window opens.

See a live node: **[fractera.ai](https://fractera.ai/en)**. The site itself runs on one.

## What a new node starts with

The first start brings the core, your Personal HQ and eleven native services. Each has its own repository, and each can be taken, read and changed.

| Part | What it does |
|---|---|
| [Fractera Core](https://github.com/Fractera/web4-node-starter-kit) | the main repository, the one you install: it knows every service and joins them together. Page: [self-hosted AI agent architecture](https://fractera.ai/en/ai-workspace-architect) |
| [Personal HQ](https://github.com/Fractera/fractera-custom-item-starter) | your proactive AI agent in Telegram, born from the custom template. Page: [proactive AI agent in Telegram](https://fractera.ai/en) |
| [Sign-in](https://github.com/Fractera/fractera-auth-starter) | who came and with which roles. Page: [Next.js auth starter](https://fractera.ai/en/starters/auth) |
| [Database](https://github.com/Fractera/fractera-data-starter) | a SQLite file for every app. Page: [SQLite database starter](https://fractera.ai/en/starters/database) |
| [File storage](https://github.com/Fractera/fractera-storage-starter) | pictures, videos and documents. Page: [self-hosted file storage starter](https://fractera.ai/en/starters/file-storage) |
| [Vector store](https://github.com/Fractera/fractera-vectors-starter) | search by meaning. Page: [vector database starter](https://fractera.ai/en/starters/vector-database) |
| **Own vectors** (you are here) | text into numbers without a key. Page: [local embeddings starter](https://fractera.ai/en/starters/embeddings) |
| [Knowledge graph](https://github.com/Fractera/fractera-graph-lightrag-starter) | things and the links between them. Page: [LightRAG starter](https://fractera.ai/en/starters/knowledge-graph) |
| [Deep memory](https://github.com/Fractera/fractera-memory-starter) | «remember» and «remind me about». Page: [long-term memory starter](https://fractera.ai/en/starters/memory) |
| [Settings](https://github.com/Fractera/fractera-config-starter) | one screen for all your sites. Page: [multi-site settings starter](https://fractera.ai/en/starters/settings) |
| [Marketplace](https://github.com/Fractera/fractera-market-client-starter) | ready starters for your node. Page: [AI marketplace client starter](https://fractera.ai/en/starters/marketplace) |
| [Fast cache](https://github.com/Fractera/fractera-redis-cache-starter) | off: the engine is not built yet. Page: [Redis cache starter](https://fractera.ai/en/starters/cache) |
| [Payments](https://github.com/Fractera/fractera-stripe-starter) | off until you enter your Stripe keys. Page: [Stripe starter](https://fractera.ai/en/starters/payments) |

New parts are born from two templates: the [custom one](https://github.com/Fractera/fractera-custom-item-starter) for apps and the [native one](https://github.com/Fractera/fractera-native-item-starter) for services. The exact versions are in the [README of the core](https://github.com/Fractera/web4-node-starter-kit#in-the-fractera-project).

<p align="center">
  <a href="https://github.com/Fractera/fractera-embeddings-starter"><img src="https://raw.githubusercontent.com/Fractera/web4-node-starter-kit/main/public/video/git-star.gif" alt="Star this repository on GitHub" width="400"></a>
</p>

## For developers

The native element `embeddings` of a Fractera node: the node's own vectors. It turns texts into 384-number vectors with one local
multilingual model, on this computer — no key, no internet, no outside service. Every vector of the node is counted here: the
vectors element, the knowledge graph and the deep memory ask it; the core and the other elements send texts to the vectors element
and count nothing themselves.

Born from `fractera-native-item-starter` v0.1.34 (node step 626-2). Two checks run on every push, on Linux x64, macOS arm64
and Windows x64: the template's `three-os.yml` (the build with every guard) and the element's own `embeddings-three-os.yml` — the
model from the release, then `test:embed`: the same vectors as the 626-1 reference counted on an Intel Mac.

### The model

`paraphrase-multilingual-MiniLM-L12-v2` (sentence-transformers): 384 numbers, about 50 languages, 128 tokens of each text (a longer
text is cut — the model was trained so), mean pooling, normalized vectors. The file is the ONNX export
`Qdrant/paraphrase-multilingual-MiniLM-L12-v2-onnx-Q` (235 MB), Apache-2.0 — see `NOTICE-MODEL.md`.

It runs inside this element's own process: `@huggingface/transformers` 3.8.1 with `onnxruntime-node` 1.21.0. Measured on the
owner's Intel Mac (node step 626-1): the same file gives the same vector in Node and in Python (cos 1.000000 on 20 of 20 texts), so
a vector counted at Fractera (the skills catalog ships ready, 627) equals the one counted on a node. `onnxruntime-node` stays at
1.21.0: 1.23 does not load on macOS 12 (its libc++ lacks `std::to_chars` for double), and 1.24+ ship no macOS Intel binary.

### The price in memory

A resident process like every element under pm2: the model loads at the start and stays — about **0.8 GB for the whole element after the load
(the server ~0.2 GB, the model ~0.6 GB), up to about 1.0 GB** while a batch of 100 texts is counted (Intel i7-6820HQ, 16 GB). One short text takes 6–25 ms, the load 2–4 s. There
is no timer, no unload and no queue of its own: one batch is counted at a time.

### Using it

Both doors are for the processes of this machine: the loopback and the node key (`X-Node-Key` — this element's `SETTINGS_SECRET`).

```
POST http://127.0.0.1:<port>/api/embed
X-Node-Key: <the node key>
{ "texts": ["Привет", "Hello"] }

→ 200 { "model": "paraphrase-multilingual-MiniLM-L12-v2", "dims": 384, "vectors": [[0.0123, …], [0.0119, …]] }
→ 401 without the key · 422 no texts, more than 256, an empty text · 503 { "error": "model_not_ready", "reason": "…" }
```

```
GET http://127.0.0.1:<port>/api/embed-status
X-Node-Key: <the node key>

→ 200 { "model": "…", "dims": 384, "ready": true, "status": "ready", "loadedMs": 3218, "rssMb": 595, "calls": 42, … }
```

`calls` counts the texts embedded since the start; a failed load names its reason in `error` (`status: "failed"`).

### Where the model lives

`npm run model` downloads the five pinned files (`lib/embed/manifest.mjs`) from THIS repository's release `model-minilm-l12-1` into
the node's data folder of the element (`SERVICE_DATA_DIR/model`, outside the build and the clone — a rebuild or a reinstall does not
download it again; without a node — the user's cache, `~/.cache/fractera-embeddings/model`) and checks the size and the sha256 of each. The build runs it (`prebuild`, softly: the site builds without the
model and the status door names what is missing). A file with another sha256 is refused by name and deleted; the element never
loads a model it has not checked, and the running element downloads nothing.

```
npm run model                      # download what is missing or wrong, check everything
npm run model -- --check           # check only
npm run model -- --from <folder>   # take the files from a local copy instead of the release
```

### Changing the model

Changing the model means recounting every stored vector of the node — the vectors element's store, the graph's spaces, the deep
memory, the skills catalog shipped by Fractera. **The owner decides.** A new model is a new release tag and new pins in
`lib/embed/manifest.mjs`; the readers set their old data aside when the model they recorded differs.

### Stopping

After the first vector, `process.exit()` aborts the process inside `onnxruntime-node` 1.21 on macOS (measured: «mutex lock failed:
Invalid argument»). So once the model is loaded, SIGINT and SIGTERM end the process by that same signal, without `exit()`
(`lib/embed/model.mjs`); nothing is lost — the element keeps no state.

### Windows and Linux

Measured by hand on the owner's Intel Mac; on Linux x64, Windows x64 and macOS arm64 by the check `embeddings-three-os` on every
push (2026-11-03: the 626-1 vectors to cos 1.000000 on all three). Not measured: a Windows without the Visual C++ runtime (the
runners have it) and a person's own Windows or Linux machine. What the package itself says:

- **Windows x64 and arm64.** The CPU build is inside `onnxruntime-node` 1.21.0 — nothing is downloaded at install. Its DLLs import
  the Microsoft Visual C++ 2015–2022 runtime (`VCRUNTIME140.dll`, `VCRUNTIME140_1.dll`, `MSVCP140.dll`, `MSVCP140_1.dll`) and
  DirectX 12 (`d3d12.dll`, `dxgi.dll`, present on every Windows 10/11 desktop). A Windows without that runtime cannot load the model:
  the status door names the missing DLLs and the official installer (`https://aka.ms/vs/17/release/vc_redist.x64.exe`, an
  administrator's yes).
- **Windows stop.** pm2 ends a process abruptly there (Windows has no stop signals), so «Stopping» above does not apply.
- **Linux x64.** The install script of `onnxruntime-node` downloads its CUDA build from GitHub on every install, GPU or not, and a
  failed download fails `npm ci` — `.npmrc` here turns it off (`onnxruntime-node-install-cuda=skip`).

### The contract a replacement must keep

- `OWN-SERVICE-PROPS/` — the passport, the element's main door (`GET /api/own-service-props`); `NODE-CONTRACT.json` — what the node needs to install it.
- The port comes from the `PORT` environment variable.
- `GET /api/health` answers 200 without a session.
- `POST /api/embed` and `GET /api/embed-status` keep their shape; the model and its size are named by the status door, never assumed by a caller.

### Run on its own

```
npm install
npm run model
npm run build
PORT=24696 SETTINGS_SECRET=<a key> node .next/standalone/server.js
```

License: MIT (the code). The model: Apache-2.0 (`NOTICE-MODEL.md`).

### Callers — who calls, whose key pays, whose history (core step 920)

Every element of the node may call this element's doors. Three things are the same in every native element; everything else — the
request, the settings, the provider — is its own. Keep this section when you rewrite the README, and name your integrations in it.

1. **Who calls** — from the key in `X-Node-Key`, never from the request: `nodeCaller()` (`lib/node-key.ts`) gives `{ kind: "node" }` or
   `{ kind: "element", id }`. An «element id» in a body is never trusted.
2. **Whose key pays** — the card (`OWN-SERVICE-PROPS/A2A-CARD.json`) says it: an integration of `process`
   (`{ kind: "integration", what, service, env, docs, keys, payer, fallback }`) and, on every door that pays, `spends: ["<ENV NAME>"]`.
   `payer: "caller"` — each caller pays with its own key, typed once by its person in the window «on behalf of» that element; without
   one — `412 no_caller_key` with the window's command, or (`fallback: "owner-for-project"`) the owner's key for a caller of the same
   project. `payer: "owner"` — the owner pays, for the project's own callers only. A caller of another owner never runs on the owner's
   key: provider licences forbid passing it on (Exa's terms, https://exa.ai/terms, 1.1 and 4.2(e)).
3. **The request** — this element's own input, as the card's `input` example shows.

Always also: the cost of the call in every answer; history and memory belong to the caller and another caller never reads them; one
line of the node's ledger per paid call (`lib/usage-ledger.cjs`) — for whom and whose key paid, never the key. Optional: the caller's own
settings (not secret) through a door of yours. How to build it — the skill `serve-callers` and `lib/callers/callers.mjs` (`paidCall`); the core checks the card on
`describe:publish` (`npm run check:passport`), and `npm run check:callers` (in the prebuild) checks the code: the key has one reader,
the card and the code agree, a door's outside call is paid through `paidCall` or marked `@owner-call` / `@free-call` with its reason. The code that calls a provider holds the key it calls with: advise a separate key for
every native element.
