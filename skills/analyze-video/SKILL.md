---
name: analyze-video
description: Analyze any video (any genre) at high density through a user-chosen lens. Ingests the video via the watch pipeline (download + frames + transcript), confirms the analysis lens (purpose/perspective), then extracts the message, dense content digest, structure, insights, and lessons in a uniform 8-section format. Use when the user wants a deep, intent-aligned analysis of a video — not just a summary.
argument-hint: "<video-url-or-path> [lens/purpose]"
allowed-tools: Bash, Read, AskUserQuestion
user-invocable: true
---

# /analyze-video — intent-aligned video analysis

This skill is the **analysis layer**. It reuses the `watch` skill for **ingestion** (download, frame extraction, transcript), then applies a uniform, lens-driven analysis framework. Ingestion and analysis are separate on purpose — the analysis framework below is identical to the Claude-app prompt in `claude-app-prompt.md`, so output is consistent across environments.

## Step 1 — Ingest the video (reuse the watch pipeline)

Find the installed `watch` script dynamically (survives version bumps) and run it on the source:

```bash
WATCH_PY=$(ls -t ~/.claude/plugins/cache/claude-video/watch/*/scripts/watch.py 2>/dev/null | head -1)
python3 "$WATCH_PY" "<source>" 2>&1
```

- Pass the video URL/path verbatim. For a section, add `--start MM:SS --end MM:SS`.
- If `WATCH_PY` is empty, the watch plugin isn't installed — tell the user to install it (`/plugin install watch@claude-video`) or paste a transcript manually, then proceed with Step 3 using the pasted text.
- The output may be persisted to a file (large). Read it, then extract: the **frame paths** (`.jpg` lines with `t=MM:SS`) and the **transcript** block.
- If a `watch`/`analyze-video` run already happened **this session** for the same video, do NOT re-run — reuse the frames and transcript already in context.

## Step 2 — Confirm the analysis lens

The lens is what makes this analysis, not a summary. If the user passed a lens/purpose in the arguments, use it. **If not**, infer a sensible default from the video's topic, then confirm with `AskUserQuestion` (offer the inferred default first, plus a couple of alternatives and a free-text option). If the user wants speed, accept a "general knowledgeable reader" default and state it.

A complete lens has three parts:
- **목적(Purpose)** — why they're watching / where the analysis will be used
- **관점/페르소나(Perspective)** — whose eyes (e.g. narrative designer, investor, educator, generalist)
- **초점·제외(Focus/Exclude)** — what to prioritize / what to ignore

## Step 3 — Read frames selectively

For talking-head/commentary videos, sample ~6 representative frames (don't read all 80 — that wastes tokens). Read all frames only when visuals carry real information (charts, code, on-screen text, demos, narrative film). Read in one message (parallel) so they're seen together. Frames carry `t=MM:SS` to align with the transcript.

## Step 4 — Analyze (the framework)

Produce the output below in Korean. **Do NOT just summarize/restate the video — select through the lens and generalize.**

**Extraction rules (invariant):**
- Insights and lessons MUST be abstracted as **관측(Observation) → 메커니즘·이유(Mechanism/Why) → 이식 가능한 원리(Transferable principle)**. The lens decides "where it applies."
- Always separate **사실(fact: what was said/shown)** from **해석(interpretation: inference)**.
- Quote only sentences that actually appear in the transcript; otherwise write "확인 불가".

**Output skeleton:**
0. **분석 렌즈** — confirmed/inferred 목적·관점·초점 (mark if inferred)
1. **TL;DR** — 3 lines, lens-angled conclusion
2. **본문 다이제스트 (Dense)** — enough that one need not watch the video. Topic-grouped (not strictly chronological), each item with `[MM:SS]` and a `[사실]/[추론]` tag. This section carries the bulk of the length.
3. **구조 분석** — first state the content type in one line (강연/인터뷰/다큐/내러티브/토론/데모/브이로그/뉴스…), then decompose with the structure that fits that type (논증·주장근거·플롯·단계·입장대립 등). Don't force an ill-fitting frame.
4. **핵심 인사이트** — table: `| 관측 | 메커니즘·이유 | 이식 가능한 원리 |` — selected by the lens, 6+ rows.
5. **레슨 런** — principles the persona applies to their own work + a "어떻게 적용" one-liner each.
6. **사실 vs 해석 분리** — 데이터 / 해석 / 검증 불가, with confidence.
7. **결정적 인용** — verbatim quote + `[MM:SS]` + lens-angled significance.
8. **미해결 질문 & 한계·리스크** — open points the video didn't answer; weaknesses of its claims/strategy.

**Adaptive rules:**
- Mark inapplicable sections `N/A (사유)`; don't pad.
- Scale length to the lens purpose: "quick" → compress §2 and §4; "deep" → expand §2.

## Step 5 — Clean up

The watch run printed a working directory. If the user won't ask follow-ups about this video, offer to delete it (`rm -rf <dir>`). If they might, leave it.
