# fractera-embeddings-starter

The native element `embeddings` of a Fractera node: the node's own vectors. It turns texts into 384-number vectors with one local
multilingual model, on this computer — no key, no internet, no outside service. Every vector of the node is counted here: the
vectors element, the knowledge graph and the deep memory ask it; the core and the other elements send texts to the vectors element
and count nothing themselves.

Born from `fractera-native-item-starter` v0.1.34 (node step 626-2). Two checks run on every push, on Linux x64, macOS arm64
and Windows x64: the template's `three-os.yml` (the build with every guard) and the element's own `embeddings-three-os.yml` — the
model from the release, then `test:embed`: the same vectors as the 626-1 reference counted on an Intel Mac.

## The model

`paraphrase-multilingual-MiniLM-L12-v2` (sentence-transformers): 384 numbers, about 50 languages, 128 tokens of each text (a longer
text is cut — the model was trained so), mean pooling, normalized vectors. The file is the ONNX export
`Qdrant/paraphrase-multilingual-MiniLM-L12-v2-onnx-Q` (235 MB), Apache-2.0 — see `NOTICE-MODEL.md`.

It runs inside this element's own process: `@huggingface/transformers` 3.8.1 with `onnxruntime-node` 1.21.0. Measured on the
owner's Intel Mac (node step 626-1): the same file gives the same vector in Node and in Python (cos 1.000000 on 20 of 20 texts), so
a vector counted at Fractera (the skills catalog ships ready, 627) equals the one counted on a node. `onnxruntime-node` stays at
1.21.0: 1.23 does not load on macOS 12 (its libc++ lacks `std::to_chars` for double), and 1.24+ ship no macOS Intel binary.

## The price in memory

A resident process like every element under pm2: the model loads at the start and stays — about **0.8 GB for the whole element after the load
(the server ~0.2 GB, the model ~0.6 GB), up to about 1.0 GB** while a batch of 100 texts is counted (Intel i7-6820HQ, 16 GB). One short text takes 6–25 ms, the load 2–4 s. There
is no timer, no unload and no queue of its own: one batch is counted at a time.

## Using it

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

## Where the model lives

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

## Changing the model

Changing the model means recounting every stored vector of the node — the vectors element's store, the graph's spaces, the deep
memory, the skills catalog shipped by Fractera. **The owner decides.** A new model is a new release tag and new pins in
`lib/embed/manifest.mjs`; the readers set their old data aside when the model they recorded differs.

## Stopping

After the first vector, `process.exit()` aborts the process inside `onnxruntime-node` 1.21 on macOS (measured: «mutex lock failed:
Invalid argument»). So once the model is loaded, SIGINT and SIGTERM end the process by that same signal, without `exit()`
(`lib/embed/model.mjs`); nothing is lost — the element keeps no state.

## Windows and Linux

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

## The contract a replacement must keep

- `OWN-SERVICE-PROPS/` — the passport, the element's main door (`GET /api/own-service-props`); `NODE-CONTRACT.json` — what the node needs to install it.
- The port comes from the `PORT` environment variable.
- `GET /api/health` answers 200 without a session.
- `POST /api/embed` and `GET /api/embed-status` keep their shape; the model and its size are named by the status door, never assumed by a caller.

## Run on its own

```
npm install
npm run model
npm run build
PORT=24696 SETTINGS_SECRET=<a key> node .next/standalone/server.js
```

License: MIT (the code). The model: Apache-2.0 (`NOTICE-MODEL.md`).

## Callers — who calls, whose key pays, whose history (core step 920)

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
