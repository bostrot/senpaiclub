---
layout: post
title: "Self-Hosting Qwen3.8 Flash Next on an M1 Ultra Mac Studio with Strata"
date: 2026-11-12T18:00:00.000Z
author: eric
description: How I run Qwen3.8 Flash Next (2-bit, 200K context) on a 64 GB M1 Ultra with Strata and hearth, what I tried to make it faster, and how it compares to oMLX.
tags:
  - llm
  - self-hosting
  - qwen
  - strata
  - apple-silicon
  - m1-ultra
  - omlx
  - benchmark
categories: [wiki]
---

My Mac Studio serves a local LLM to everything in the house: Open WebUI, coding agents and a few scripts. For the last few weeks it has been Qwen3.8 Flash Next, a big mixture-of-experts model, at around 50 tokens per second. This post is the whole setup, the things that did not work, and some benchmarks against oMLX at the end.

> **Update, 30 November:** I've since switched my default to Inkling-2-Mini on oMLX (17 GB, Lightning MTP, ~40–50 tok/s). Flash Next on Strata is still a bit faster and stays installed as a fallback, but Inkling is much smaller and one fewer moving part. Numbers are in the benchmark table below.

## The machine

- **Mac Studio, Apple M1 Ultra:** 20 CPU cores, 64 GPU cores
- **Memory:** 64 GB unified memory
- **Disk:** 1 TB internal SSD
- **OS:** macOS 27.2

64 GB is the constraint for everything below. Flash Next does not fit into it at any normal quantization, so the whole trick is a model format and an engine that only keep the hot part in memory.

## The model

Qwen3.8 Flash Next has 48 layers and 512 routed experts, of which 10 are used per token, plus a 262K context. Two things make it work on this Mac:

- **A 2-bit GSQ-RCO quantization** ([ISTA-DASLab](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF)). The weights shard of the Q2_0 tier is 38 GB.
- **The n-gram table lives on the SSD.** The second shard (28.8 GB) is a per-layer n-gram embedding table. It is a lookup table, not a matrix multiplication, so the engine reads the rows it needs straight from the SSD.

I use the abliterated build from [SC117](https://huggingface.co/SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF). It swaps only 144 tensors for their abliterated versions and keeps every other GSQ value as it was, so speed and quality are the same as the original Q2_0.

On disk that comes to 35 + 27 GB for the two shards, 0.9 GB for the vision projector (images work too) and 0.85 GB for the MTP draft layer that does the speculative decoding.

## The engine: Strata

[Strata](https://github.com/Niko1221/Strata) is built for exactly this kind of model: experts stay mapped from the GGUF files, a small cache of hot experts sits on the GPU and an MTP draft layer guesses tokens ahead. Its installer has a menu of Flash Next tiers and writes a run config.

On macOS I had to build the engine myself. The released 0.1.50 Metal engine had a broken memory guard and lost the conversation's K/V between requests on Metal. [PR #3541](https://github.com/Niko1221/Strata/pull/3541) fixes both, so I built that branch (CMake, metal-cpp, llama.cpp at the matching commit) and pointed the config's `exe` at it. Once a release contains the PR, I will switch back.

The engine arguments that matter:

```text
--pack packs/q2_0-abliterated          # dense weights + tokenizer, 1.4 GB
--native  ...Q2_0-00001-of-00002.gguf   # experts, mapped in place
--ple-gguf ...Q2_0-00002-of-00002.gguf  # the n-gram table, read from SSD
--mmap-experts --expert-cache 64
--spec 2 --mtp mtp/rt                   # MTP speculative decoding
--max-context 204800 --vision
```

with `STRATA_METAL_STREAM=0`. It starts as a preset:

```bash
strata launch --preset "Q2_0 200K" --access local --port 8081 --no-tui --yes
```

A cold start after a reboot takes about 15 minutes, because 60 GB of model has to come off the SSD once. A restart while the files are still in the page cache takes 10 to 15 seconds.

## hearth: don't re-read long chats

Agents and Open WebUI like to send small side requests (titles, tags, summaries) in between turns of a long conversation. Strata keeps only one conversation hot, so after such a side request the next turn read the whole 25K-token chat again.

[hearth](https://github.com/caporalCoder/hearth) is a small proxy in front of Strata that saves the conversation state through Strata's slot save/restore API and restores it when the chat comes back. I run a patched copy (API keys on both sides, a minimum size before saving, no restore when Strata still holds the conversation).

| Situation | Without hearth | With hearth |
|---|---|---|
| Back to a long chat after a side request | ~48 s | **2 s** (restore 0.2 s) |
| Back to a long chat after a Strata restart | ~41 s | **8 s** |

A 25K-token conversation is about 570 MB as a snapshot and is saved in 0.15 s.

### Zero data retention

I don't want chats on the SSD. hearth's cache folder (and with it Strata's `slot_save_path`) now lives on a 10 GiB RAM disk that `start-hearth.sh` creates at startup:

```bash
DEV=$(hdiutil attach -nobrowse -nomount ram://20971520 | awk '{print $1}')
diskutil erasevolume HFS+ HearthRAM "$DEV"
touch /Volumes/HearthRAM/.metadata_never_index   # keep Spotlight out
```

hearth is capped at 5 GB because Strata refuses to save unless 4 GiB stay free on that volume. Snapshots disappear on reboot, which is the point.

The full chain is LiteLLM → hearth (`:8080`) → Strata (`127.0.0.1:8081`). Strata and hearth both start at login through LaunchAgents, and hearth waits until Strata reports the model as loaded.

## What did not make it faster

### Gyro-S: smaller files, half the speed

The Strata menu also offers the Gyro-S and Gyro-M tiers, which use trellis-coded expert formats. I tried the abliterated Gyro-S file (58.5 GB):

| | Q2_0 | Gyro-S |
|---|---|---|
| Decode | **~50 tok/s** | ~22 tok/s |
| With every expert held in a 28 GB arena | – | ~24 tok/s |

Decoding trellis formats is compute-bound on the M1's GPU. Keeping all experts in memory barely helps, and Strata's tuner can't fix it either, because on Metal it only tunes one setting (`spec_min_p`). I went back to Q2_0.

### Engine flags

Strata's Metal tuner reported +3% from `spec_min_p 0.5` and skipped everything else as "not a Metal setting". So I A/B-tested the engine flags it doesn't try with Strata's own `tools/ab_engine.py`: two rounds, the server restarted for every arm, three short chats and one 6,345-token prompt.

| Arm | Short chats (tok/s) | Long prompt (tok/s) |
|---|---|---|
| **Current (`--spec 2`)** | 53–60 | 48.8 |
| `--spec 4` | 42 | 37.0 |
| `--expert-cache 2048` | 53–61 | 47.5 |
| `--lookup-chain 3` | 52–59 | 48.8 |
| `--mtp-q4 all` | 53–60 | 48.8 |

A wider draft window is clearly worse: too many guesses get thrown away. Everything else is noise. On this machine the limit is the memory bandwidth needed for the experts of each token, and no flag changes that.

One gotcha with `ab_engine.py`: if your config has an `api_key`, its readiness check gets a 401 and waits for 30 minutes. Use a copy of the config without the key.

## Benchmarks: Strata vs oMLX

I also run [oMLX](https://github.com/jundot/omlx) for smaller MLX models, so how does it compare? There is no MLX build of Flash Next, so this compares the models I would actually pick on each engine. For fairness:

- **Only one server at a time:** the other one was stopped.
- **Same client:** one streaming script for both. Decode speed is counted after the first token.
- **Same prompts:** the ones `ab_engine.py` uses, with thinking off, temperature 0 and at most 256 tokens.
- **Medians:** two rounds per model.
- **oMLX settings:** `omlx serve --no-cache` with one request at a time.

| Engine · model | On disk | Short chats (tok/s) | Long prompt (tok/s) | First token, short | First token, 6,345-token prompt |
|---|---|---|---|---|---|
| **Strata · Qwen3.8 Flash Next Q2_0** | 38 GB + 28.8 GB table | 51–59 | 47.0 | 0.4 s | 10.6 s |
| oMLX · Qwen3.6-35B-A3B oQ2.5e + MTP | 14 GB | 102–112 | 91.0 | 0.1–0.2 s | 4.8 s |
| oMLX · Qwen3.8-27B 4-bit (dense) | 15 GB | 30 | 27.7 | 0.3–0.5 s | 31.6 s |
| oMLX 0.8.3 · Inkling-2-Mini oQ4e + MTP | 17 GB | 39–50 | 42.0 | 0.5 s | 11.3 s* |
| oMLX 0.8.3 · Inkling-2-Mini oQ4e, MTP off | 17 GB | 35 | 33.0 | 0.4–0.5 s | 11.2 s* |

A third model, Cyber-Tiel-Coder-35B-A3B oQ4e (20 GB), never ran: oMLX's memory guard refused it with a 507.

\* Inkling 2 Mini was measured later (26 November, oMLX 0.8.3) with the same script and settings. Its tokenizer turns the long prompt into 8,432 tokens, so it reads it at ~750 tok/s. With thinking off it still writes a short reasoning note first (oMLX maps that to its minimum effort); those tokens count as output. Lightning MTP adds 10–45% on decode (most on code) and gives the same greedy output as without it.

What I take from it:

- **The small MoE on oMLX is twice as fast.** Qwen3.6-35B-A3B with only about 3B active parameters is the speed king on this machine: ~105 tok/s, and prompts are read twice as fast. For quick tool calls and short answers, it is hard to beat.
- **Flash Next is much bigger and still almost 2× faster than the dense 27B**, and it reads long prompts three times faster. It is the strongest model I can run at a usable speed, which is why it is my default.
- **Prompt processing:** Strata reads a 6K prompt at ~600 tok/s. Through hearth, a long agent conversation hardly ever has to be read again anyway.
- **Inkling-2-Mini is the practical middle ground.** At 17 GB it is a quarter of Flash Next's footprint, MTP gets it to 40–50 tok/s, and it needs no extra proxy to stay fast in long chats. That is why it became my default.

## Memory

With Strata loaded, the process has a physical footprint of about 13 GB. On top of that come up to 30–45 GB of model file pages, which macOS counts as cache and can drop. That leaves room for oMLX with a small model. Strata, a 27B on oMLX and ComfyUI for images all at once did not fit, though: swap grew to 30 GB. ComfyUI now unloads its models after two idle minutes.

## Summary

- **Qwen3.8 Flash Next Q2_0** on Strata: ~50 tok/s decode, ~600 tok/s prompt, 200K context, images, on a 64 GB M1 Ultra.
- **hearth** with a RAM disk keeps long chats instant and keeps nothing on the SSD.
- **On this machine, the defaults are already the fastest.** Gyro-S, bigger expert caches and wider drafts did not help.
- **For speed, oMLX with a 35B-A3B is faster.** For the biggest model that still feels fast, Flash Next on Strata wins.
- **Day to day, I now run Inkling-2-Mini on oMLX:** a bit slower than Flash Next, far smaller and simpler, with Strata kept as a fallback.
