# Attest

**A camera supervisor that confirms, with evidence, that each step of a written procedure was actually done.**

Paste a written procedure, point a webcam at the work, and Attest watches it happen. Meta's SAM 3.1 tracks every tool and part the procedure names, Muse Spark judges each step from the video as it happens, and a deterministic state machine turns those judgments into a timeline of completed steps, skipped steps and safety violations, each one backed by the clip, the tracked objects and the confidence that justified it.

It works from any written procedure, with no training data and no per-task model.

Built solo for the Meta Global AI Developer Hackathon (October 2026) and deployed to `tryattest.dev` for the event. Every line of code in this repository was written during the hackathon window, starting October 26, 2026 at 12:00 ET; the commit history is the record.

---

## The problem

Manufacturers, maintenance crews, labs and kitchens all run on written procedures. What they can prove afterwards is a signed checklist. Nobody can show that step 4 was actually done, or that the power was off before someone reached into the machine.

Attest is that proof: an auditable record of what the camera saw, step by step, with nothing filled in where it could not see.

## How it works

```mermaid
flowchart LR
    T[Written procedure] -->|Muse Spark 1.3| D[Validated procedure draft]
    D -->|a person reviews| A[Approved procedure]
    C[Browser webcam] -->|WebCodecs H.264, 4 s MP4 segments| W[Cloudflare Worker]
    W --> DO[Session Durable Object]
    DO -->|one request per object| SAM[SAM 3.1 tracking]
    DO -->|clip + tracks + state| SP[Muse Spark observation]
    SAM --> SM[Deterministic state machine]
    SP --> SM
    A --> SM
    SM -->|step and safety events with evidence| WS[WebSocket to the browser]
    SM --> DB[(D1 events, R2 clips)]
```

1. **Read the procedure.** Muse Spark turns plain text into a structured procedure: steps, the objects the camera must find, what "done" looks like for each step, which steps depend on which, and safety rules such as "gloves on before touching the bracket". The reply must pass a Zod schema with cross-field checks or it is rejected; it is never repaired. A person approves the procedure before any session can use it.
2. **Capture.** The browser encodes the camera with WebCodecs (H.264, 1280x720, 12.5 fps) and muxes a standalone MP4 every 4 seconds, because SAM 3.1 accepts H.264 MP4 and rejects WebM. Each segment is uploaded once, with its SHA-256 checked on arrival.
3. **Observe.** For each segment, the session's Durable Object sends SAM 3.1 one tracking request per relevant object and asks Muse Spark for a structured observation of the clip, given the tracked objects, the current state and the last three segment summaries. Both models reuse one Files API upload.
4. **Decide.** A deterministic state machine, not the model, sets every state. Muse Spark reports what it sees; the code decides what that means.
5. **Record.** Every change becomes an event with its evidence (clip, confidence, rationale, which segment's tracks it used), stored in D1 and pushed to the browser over a WebSocket that resumes from the last event after a reconnect.

## Engineering decisions

**The model observes; code decides.** `worker/perception/state.ts` is a set of pure functions with five rules: a step completes only with a validated observation above threshold, after its dependencies and while unblocked; a later step seen before its dependency marks that dependency "not observed" and tells the worker; the worker can confirm an unobserved step; safety rules block their step while violated; and a gap changes nothing.

**Never fabricate.** Any period the system could not observe (a failed or slow model call, a spend cap, a dropped upload) is recorded as a gap event. Nothing is inferred across a gap, no event is ever invented, and fixtures are test inputs only: nothing on the deployed path reads them.

**Exactly once, in order.** Up to three segments are processed at once, because a segment takes about 8 seconds to judge against one arriving every 4 seconds, but results are applied strictly in segment order. Events, tracks and model-call records are written with idempotency keys, so a retried upload or a replayed alarm cannot create a duplicate event.

**Cost is a design constraint.** Spend caps of $15 per session and $30 per day are checked in code before every segment, against that segment's worst case. Muse Spark's prompt is built so its prefix is identical for every segment of a procedure, which makes prompt caching work. Each segment only asks about the next step and the two after it, so SAM only tracks the objects those steps need.

**Contracts first.** Every message, event and model reply is a versioned Zod schema in `shared/contracts/`, written before feature code and specified field by field in `docs/contracts.md`. The same schemas generate the strict JSON Schemas used for Muse Spark's structured output. The Worker refuses to start with any model ID outside the allowed list.

**A public repo that cannot leak.** Secrets live only in Wrangler secrets. Every merge is gated on typecheck, lint, unit tests and a full-history gitleaks scan; gitleaks is pinned by SHA-256, every GitHub Action is pinned by commit SHA, and the scan refuses to run if a branch adds a config or ignore file that could hide a finding. A path check fails any change outside the ownership map in `docs/ownership.md`. The CI checks have 54 unit tests of their own, each written to fail first.

## Results

Measured on real webcam footage of the demo procedure (`docs/demo-procedure.md`: mount a computer case fan on its bracket and connect it to a fan controller; 8 steps, 2 safety rules), on the final code.

| Run | What happened | Model spend |
| --- | --- | --- |
| Live session, 60 s, real webcam | Steps 1, 2 and 3 confirmed and the gloves rule satisfied, with no false skip. A 20-second network cut mid-session: uploads retried, the socket reconnected and resumed, no event was lost and every segment was processed in order. | $0.78 for 85 model calls |
| Replay of 15 recorded segments, one every 4 s | Every segment started processing within 645 ms of arriving; results applied in segment order; the same three steps confirmed, no false skip, no gap. | $0.80 for 86 model calls |
| Duplicate upload of a finished segment | Answered in 27 ms; no new event, segment or model call. | $0 |
| Compiling the demo procedure | 8 steps, 8 tracked objects, 2 safety rules and their dependencies, valid on the first draft. | about $0.03 to $0.05 |

What the optimizations bought:

- **Prompt caching:** a second Muse Spark call cached 1,763 of its 1,826 input tokens, halving its cost ($0.0056 to $0.0028).
- **Observe window:** asking only about the next steps cut SAM calls from 120 to between 69 and 86 per 15 segments.
- **Three segments in flight:** live queue wait fell from growing past 65 seconds by the end of a minute to between 22 ms and 3.1 s outside the network cut.

Every run, with its session ID, event IDs, timings and cost, is in [`AGENT_NOTES.md`](AGENT_NOTES.md), including what failed and why.

## How it was built

One engineer and Claude Code agent sessions. The spec (`docs/spec.md`) and the contracts (`docs/contracts.md`) came first. After that, each piece of work was one agent session with one goal, started on my go and ended by a single push. Every session ran a fresh-context reviewer on its own diff before reporting, and wrote a handoff of what works, what it measured and what is left to [`AGENT_NOTES.md`](AGENT_NOTES.md). I reviewed and merged every change. The agent protocol is in [`CLAUDE.md`](CLAUDE.md) and the prompt format in [`docs/agent-prompts.md`](docs/agent-prompts.md).

## Repository layout

| Path | What it holds |
| --- | --- |
| `worker/` | Cloudflare Worker on Hono: procedure and session API, Session Durable Object, D1 migrations, Meta API clients |
| `worker/perception/` | SAM 3.1 and Muse Spark clients, segment pipeline, state machine, thresholds |
| `worker/procedure/` | Procedure compiler (text to a validated procedure draft) |
| `web/` | React app: paste, review and approve a procedure, then capture and stream a live session |
| `shared/contracts/` | Versioned Zod schemas shared by the Worker, the web app and the scripts |
| `scripts/` | Clip replay through the production path, procedure compile, first-clip probe |
| `fixtures/` | Recorded real responses from Meta's APIs, for tests only |
| `docs/` | Spec, contracts, demo procedure, ownership map, agent prompt format |

## Run it locally

You need Node 24.2 or later, Chrome (for WebCodecs H.264 capture), `ffprobe` for the replay script, and a Meta Model API key.

```sh
corepack enable
pnpm install
pnpm --filter @attest/web build
cd worker
printf 'META_API_KEY=your-key\nSESSION_SIGNING_KEY=a-long-random-string\n' > .dev.vars
pnpm exec wrangler d1 migrations apply attest --local
pnpm exec wrangler dev
```

Open the local URL in Chrome, paste a procedure (or `docs/demo-procedure.md`), approve it and start a session.

To replay the recorded clip through the full production path and check every message against the stored rows, run this from the repository root while `wrangler dev` is running:

```sh
pnpm tsx scripts/replay-clip.ts --clip fixtures/clips/first-clip.mp4
```

Checks:

```sh
pnpm typecheck
pnpm lint
pnpm test
```

## Limits and next steps

- **Muse Spark sets the pace.** A segment's observation takes a median of 7 to 8 seconds, with outliers of 12 to 18 seconds; running three segments at once keeps the queue short, but faster detection needs a shorter Spark output or a faster model.
- **Some objects are hard to track by name.** SAM found "USB fan controller" on no frame in any run; Muse Spark could still see it.
- **False skips are guarded, not solved.** Muse Spark sometimes reports a step "in progress" while its parts lie apart. A higher confidence threshold for skips (0.9 against 0.7 to complete) keeps that from raising a false alarm in the measured runs; a two-segment rule is the likely fix.
- **Not built yet from the original plan:** voice commands with Muse Voice Transcribe, Muse Image reference pictures for each step, live tracking outlines drawn on the video, report export, and an accuracy table from labeled recordings.
- **Hardening still to do:** the API routes have no rate limiting or bot check yet, and the application logic is verified with recorded replays and live runs rather than unit tests; the unit tests cover the CI checks.

## Built with

- **Meta Model API:** SAM 3.1 (`sam-3.1`) for text-prompted video tracking, Muse Spark 1.3 (`muse-spark-1.3`) for procedure compiling and segment observation, and the Files API.
- **Other components, all open source or third party:** Cloudflare Workers, Durable Objects, D1 and R2; Hono; Zod; React; Vite; mp4-muxer; the browser's WebCodecs API; TypeScript; Vitest; ESLint; gitleaks.

## License

Apache-2.0. See [LICENSE](LICENSE).

Built by [Thomas Bernier](https://www.linkedin.com/in/thomasbernierr) · [github.com/thomasbernier97](https://github.com/thomasbernier97)
