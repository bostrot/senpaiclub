---
layout: post
title: "Self-Hosting LLMs on an M1 Ultra Mac Studio: Qwen3.8 Flash Next, Inkling and Qwen4"
date: 2026-11-12T18:00:00.000Z
updated: 2026-12-09
author: eric
description: "How I run local LLMs on a 64 GB M1 Ultra: Qwen3.8 Flash Next (2-bit, 200K context) on Strata with hearth, then Inkling-2-Mini and now Qwen4-35B-A3B on oMLX, with one benchmark table for all of them."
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

> **Update (Dec 2026):** The setup has moved on twice since I wrote this. In late November I switched from Flash Next on Strata to Inkling-2-Mini on oMLX: a bit slower, but 17 GB instead of a 60 GB model, with Lightning MTP and no extra proxy. On 4 December Qwen4-35B-A3B replaced Inkling: 65–90 tok/s on short chats, it reads images, it ships with an MTP head, and with its n-gram table on the SSD it needs only ~23 GB of RAM. Inkling and the Flash Next model files for Strata are deleted now. The Flash Next setup below stays as it was; [Qwen4](#qwen4-35b-a3b) has its own section, and the [benchmarks](#benchmarks) now compare all three in one table. On 9 December I added a section on [parallel requests](#parallel-requests).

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

## Qwen4-35B-A3B

Qwen released [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) (Apache 2.0) on 3 December, and a day later mlx-community had an [oQ4e + MTP build](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp) made with oMLX's own quantizer: 35 GB, ~4.8 bits per weight for the language model, vision encoder in BF16, MTP head included. It needs oMLX 0.8.5, Trust Remote Code, and the Homebrew install with `--with-grammar`, because its tokenizer code imports `xgrammar`.

It is a 35B mixture of experts with 3B active per token, like Qwen3.6, plus a 20B n-gram embedding table that is only looked up, never computed. Turning on SSD N-gram Offload keeps that 12 GB table on disk, so the model sits at ~23 GB.

**Long prompts:** I also ran 30K- and 120K-word versions of the benchmark's word list. Qwen4's tokenizer makes 25% fewer tokens of them than Inkling's (126K instead of 168K), and Qwen4 reads them faster: 1,183 tok/s at 32K and 849 tok/s at 126K tokens, against 863 and 588 tok/s for Inkling. Through LiteLLM, in the SSD-offload setup I actually run, a 120K-token prompt with a code word hidden at the start took 153 s, and the answer was right. The server stayed under 30 GB.

**Images:** Qwen4 reads images, which Inkling-2-Mini couldn't do in my setup. Asked to describe a 1181×767 screenshot (920 prompt tokens), its first token came after 4.9 s cold and 0.9 s on a repeat, and it read the window and dialog titles correctly.

**A quick quality check (subjective):** I gave both models the same seven prompts with thinking off and greedy decoding: three small reasoning questions (bat and ball, counting days across February, an age ordering), a mental-arithmetic question in German, a rainy-day ideas list, a short note to the neighbours in German, and a three-sentence German explanation. Both got every factual answer right. Qwen4 answers with no thinking at all when it's off, where Inkling still writes 300–1,100 characters of notes first. To me, Qwen4's German reads more natural and its lists are more concrete, but one sentence in its tumble-dryer explanation was muddled. Seven prompts judged by me is a vibe check, not a benchmark.

## Benchmarks

I also run [oMLX](https://github.com/jundot/omlx) for MLX models, so how does it compare? There is no MLX build of Flash Next, so this compares the models I would actually pick on each engine.

**Method:** every row uses the same client script and the same prompts (the three short chats and the long word-list prompt from Strata's `ab_engine.py`), with thinking off, temperature 0 and at most 256 tokens. Only one server ran at a time, with one request at a time (`omlx serve --no-cache` on oMLX). Each number is the median of two rounds. Decode speed is counted after the first token, and prefill is prompt tokens divided by time to first token on the long prompt. All of it ran on the Mac Studio above (M1 Ultra, 64 GB). Engines: Strata 0.1.50 with PR #3541, and oMLX for the rest: the first two oMLX rows are from the original post in November, Inkling on 0.8.3 is from 26 November, and Inkling and Qwen4 on 0.8.5 are from 4 December.

<div class="wide-table">

| Engine · model | Quantization · on disk | Short chats (tok/s) | Long prompt (tok/s) | First token, short | First token, long | Prefill (tok/s) | 30K words¹ | 120K words¹ | Peak memory² | Vision |
|---|---|---|---|---|---|---|---|---|---|---|
| Strata · Qwen3.8 Flash Next | 2-bit GSQ-RCO Q2_0 · 38 GB + 28.8 GB table | 51–59 | 47.0 | 0.4 s | 10.6 s | ~600 | – | – | ~13 GB + file cache | yes |
| oMLX · Qwen3.6-35B-A3B + MTP | oQ2.5e · 14 GB | 102–112 | 91.0 | 0.1–0.2 s | 4.8 s | – | – | – | – | – |
| oMLX · Qwen3.8-27B (dense) | 4-bit · 15 GB | 30 | 27.7 | 0.3–0.5 s | 31.6 s | – | – | – | – | – |
| oMLX 0.8.3 · Inkling-2-Mini + MTP | oQ4e · 17 GB | 39–50 | 42.0 | 0.5 s | 11.3 s | ~750 | – | – | – | no |
| oMLX 0.8.3 · Inkling-2-Mini, MTP off | oQ4e · 17 GB | 35 | 33.0 | 0.4–0.5 s | 11.2 s | ~750 | – | – | – | no |
| oMLX 0.8.5 · Inkling-2-Mini + MTP | oQ4e · 17 GB | 46–55 | 51.4 | 0.3–1.1 s | 9.9 s | 865 | 49 s · 35 tok/s | 286 s · 45 tok/s | 22 GB (27 GB at 120K) | no |
| oMLX 0.8.5 · Inkling-2-Mini, MTP off | oQ4e · 17 GB | 53 | 48.1 | 0.2–0.3 s | 8.7 s | 975 | – | – | 21 GB | no |
| **oMLX 0.8.5 · Qwen4-35B-A3B + MTP, table on SSD (what I run)** | oQ4e (~4.8 bpw) · 35 GB | **65–89** | **65.9** | 0.2 s | 8.6 s | 775 | – | – | **23 GB** | yes |
| oMLX 0.8.5 · Qwen4-35B-A3B + MTP, table in RAM | oQ4e (~4.8 bpw) · 35 GB | 69–75 | 35.7³ | 0.2–0.4 s | 8.6 s | 748 | 27 s · 42 tok/s | 149 s · 35 tok/s | 35 GB (40 GB at 120K) | yes |
| oMLX 0.8.5 · Qwen4-35B-A3B, MTP off, table in RAM | oQ4e (~4.8 bpw) · 35 GB | 61–65 | 55.1 | 0.3 s | 8.5 s | 754 | – | – | 35 GB | yes |

</div>

"–" means I didn't measure it. A third model, Cyber-Tiel-Coder-35B-A3B oQ4e (20 GB), never ran: oMLX's memory guard refused it with a 507.

The long prompt is the same text for everyone, but the tokenizers differ: 6,345 tokens for Flash Next, 8,432 for Inkling and 6,356 for Qwen4. Qwen4 stops after 136 tokens there, so its long-prompt decode is a short sample. Short-chat decode moves a lot between runs (Qwen4 with MTP: 53–105 tok/s across all runs), so read the ranges, not single numbers. oMLX 0.8.5 made Inkling itself 5–20% faster than 0.8.3. With thinking off, Inkling still writes a short reasoning note first (oMLX maps that to its minimum effort); those tokens count as output. MTP gives the same greedy output as without it.

¹ Longer versions of the same word list, one run each, MTP on, table in RAM. Each cell is first token · decode. That is 32K and 126K tokens for Qwen4, 42K and 168K for Inkling.

² Peak physical footprint of the oMLX server during the run, measured only on 4 December. For Strata, the process itself is about 13 GB, plus up to 30–45 GB of model file pages that macOS counts as cache (see [Memory](#memory)).

³ With the 12 GB n-gram table in RAM, Qwen4 needs ~35 GB, and on this Mac that pushed macOS into swap (other apps were running, as they are day to day). Long-prompt decode then dropped to 27–44 tok/s. With the table on SSD, oMLX reads only the rows each token needs, and it was as fast or faster in every test. That is the setting I run.

What I take from it:

- **Qwen4-35B-A3B with the table on SSD is the best all-rounder.** It is ~40% faster than Inkling on short chats, reads long prompts faster, handles images, and uses only a bit more RAM than Inkling did. That is why it is my default now.
- **On a 64 GB Mac that does other things too, the SSD offload is worth it.** Keeping 12 GB more in RAM cost speed through swap and gained nothing.
- **Qwen3.6-35B-A3B at 2.5 bits is still the speed king.** With only about 3B active parameters, it does ~105 tok/s and reads prompts twice as fast as Strata. For quick tool calls and short answers, it is hard to beat.
- **Flash Next is much bigger and still almost 2× faster than the dense 27B**, and it reads long prompts three times faster. It is the strongest model I can run at a usable speed, which is why it was my default until late November.
- **Inkling-2-Mini was the practical middle ground.** At 17 GB it is a quarter of Flash Next's footprint, MTP gets it to 40–55 tok/s, and it needs no extra proxy to stay fast in long chats.

## Parallel requests

*Added 9 December 2026.*

Open WebUI and a couple of coding agents sometimes hit the Mac at the same time, so how many requests should oMLX work on at once? Its scheduler setting `max_concurrent_requests` decides that. I measured it on 9 December with oMLX 0.8.5 and Qwen4-35B-A3B oQ4e: thinking off, 256-token answers, prompt cache not written, parallel requests sent through the OpenAI API. Output tok/s is end to end: completion tokens divided by the whole request time, prefill included. All rates are in tok/s.

**Short prompts (~630 tokens):**

| Limit | Parallel | Output, total | Output per request | Prefill per request¹ | First token |
|---|---|---|---|---|---|
| 2 | 1 | 44 | 44 | 333 | 1.9 s |
| 2 | 2 | 73 | 38 | 333 | 1.9 s |
| 2 | 4 | 77 | 28 | 132 | 4.8 s |
| 2 | 8 | 78 | 20 | 57 | 11.2 s |
| 4 | 1 | 42 | 42 | 392 | 1.6 s |
| 4 | 2 | 62 | 31 | 319 | 2.0 s |
| 4 | 4 | 66 | 17 | 121 | 5.2 s |
| 4 | 8 | 82 | 14 | 50 | 12.5 s |
| 8 | 1 | 51 | 51 | 572 | 1.1 s |
| 8 | 2 | 76 | 38 | 396 | 1.6 s |
| 8 | 4 | **103** | 26 | 225 | 2.8 s |
| 8 | 8 | 89 | 12 | 111 | 5.7 s |

**Long prompts (~11,800 tokens):**

| Limit | Parallel | Output, total | Output per request | Prefill per request¹ | First token |
|---|---|---|---|---|---|
| 2 | 1 | 19 | 19 | 1,219 | 9.7 s |
| 2 | 2 | 20 | 10 | 631 | 18.7 s |
| 2 | 4 | 19 | 7 | 370 | 32.0 s |
| 2 | 8 | 18 | 5 | 194 | 60.7 s |
| 4 | 1 | 18 | 18 | 1,204 | 9.8 s |
| 4 | 2 | 19 | 10 | 610 | 19.4 s |
| 4 | 4 | 17 | 5 | 369 | 32.1 s |
| 4 | 8 | 13 | 3 | 130 | 90.6 s |
| 8 | 1 | 15 | 15 | 986 | 12.0 s |
| 8 | 2 | 17 | 9 | 663 | 17.8 s |
| 8 | 4 | 15 | 4 | 259 | 45.4 s |
| 8 | 8 | 18 | 2.5 | 153 | 77.4 s |

¹ Prompt tokens divided by the average time to first token, so it includes the time a request waited in the queue.

- **Short chats share decoding well.** With a higher limit, several requests decode together: at 4 parallel, limit 8 gives about a third more total output than limit 2.
- **Long coding prompts just take turns.** Reading an 11,800-token prompt keeps the GPU busy on its own, so parallel requests mostly wait for each other. Total output stays at ~13–20 tok/s whatever the limit, and only the wait grows.
- **I keep the limit at 2.** My heavy traffic is coding agents with long prompts, where a higher limit buys nothing.

Each number is a single run, and other clients were using the Mac at the same time, so take them as a rough picture, not exact values. The real bottleneck is prefill: a single request on the M1 Ultra reads a 12K-token prompt at about 1,200 tok/s. M5-generation chips with neural accelerators in the GPU read prompts several times faster, and that is what would help several coding agents running in parallel.

## Memory

With Strata loaded, the process has a physical footprint of about 13 GB. On top of that come up to 30–45 GB of model file pages, which macOS counts as cache and can drop. That leaves room for oMLX with a small model. Strata, a 27B on oMLX and ComfyUI for images all at once did not fit, though: swap grew to 30 GB. ComfyUI now unloads its models after two idle minutes.

## Summary

- **Qwen3.8 Flash Next Q2_0** on Strata: ~50 tok/s decode, ~600 tok/s prompt, 200K context, images, on a 64 GB M1 Ultra.
- **hearth** with a RAM disk keeps long chats instant and keeps nothing on the SSD.
- **On this machine, the defaults are already the fastest.** Gyro-S, bigger expert caches and wider drafts did not help.
- **For speed, oMLX with a 35B-A3B is faster.** For the biggest model that still feels fast, Flash Next on Strata wins.
- **Day to day, I ran Inkling-2-Mini on oMLX from late November:** a bit slower than Flash Next, far smaller and simpler.
- **Since 4 December, Qwen4-35B-A3B on oMLX is my default:** 65–90 tok/s on short chats, images, ~23 GB in RAM with the n-gram table on SSD.
- **Parallel requests help short chats, not long coding prompts:** prefill saturates the M1 Ultra, so oMLX stays at 2 concurrent requests.
