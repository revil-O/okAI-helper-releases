# Measurements

The same figures as charts: [BENCHMARKS.md](BENCHMARKS.md) (and site/benchmarks/ for the website), written by
`npm run benchmarks` from tools/benchmarks_data.mjs.

All numbers on the Mac mini M4 with 16 GB (target machine) unless noted. llama.cpp build 9660 (Homebrew, ggml 0.15.1),
mlx 0.32.4 / mlx-lm 0.32.2. Prompt 512 and 128 generated tokens unless noted; 3 runs, averages.

## Spike 2026-11-05: models that fit into memory

| Model | Engine | Prompt t/s | Generation t/s | Peak memory |
| --- | --- | ---: | ---: | ---: |
| Ministral-3 8B Instruct 2512, Q4_K_M (4.83 GiB) | llama.cpp, Metal | 211.9 | 19.7 | – |
| Ministral-3 8B Instruct 2512, MLX 4 bit (5.63 GB) | mlx-lm | 220.0 | 21.7 | 5.3 GB |
| Qwen3-4B, MLX 4 bit (2.28 GB) | mlx-lm | 434.2 | 41.1 | 2.9 GB |

The two Ministral files are quantized differently (Q4_K_M vs. MLX 4 bit), so the engine comparison is approximate:
MLX about 10 % faster in generation for this model.

## Spike 2026-11-05: gateway overhead

`llama-server` (Ministral-3 8B Q4_K_M, context 4096) direct vs. through a minimal Node streaming proxy with a token
check (stand-in for the planned gateway). 128 tokens, temperature 0, 5 runs each, two rounds interleaved.

| Path | Time to first token | Total | Tokens/s |
| --- | ---: | ---: | ---: |
| direct | 58.9 / 59.1 ms | 6667 / 6675 ms | 19.4 / 19.3 |
| through proxy | 60.7 / 60.2 ms | 6662 / 6719 ms | 19.4 / 19.2 |

About 1.5 ms more to the first token, no measurable loss in throughput.

## Spike 2026-11-05: external SSD

`dd` of 4 GB from a file not read before on the external USB SSD (APFS, /Volumes/2TB_FangX): 0.97 GB/s.

## Spike 2026-11-05: models bigger than memory (mmap streaming)

Run from 14:06 (Qwen3-32B Q4_K_M 18.40 GiB dense and Qwen3-30B-A3B Q4_K_M MoE, both from the external SSD, first
with `-ngl 99`, then `-ngl 0`, then MoE with `-ncmoe 99`) ended in a **kernel panic** at 14:31: `watchdog timeout:
no checkins from watchdogd in 93 seconds`. The panic report shows 1,011,622 wired pages of 16 KB = **16.6 GB wired**,
compressor 7 % and swap OK — the whole memory was wired, so nothing could be compressed or swapped. Metal reports
`recommendedMaxWorkingSetSize = 12713 MB` on this Mac. Most likely cause: a model bigger than memory handed to Metal
(GPU offload of an mmap'd file wires its pages; see the ik_llama.cpp RFC #1833 note that wired memory on Apple Silicon
is neither compressed nor swapped). Which of the four runs was active is not known: the log was on the external SSD,
which was not detected after the reboot.

Repeat with a guard (kills llama-bench above 11 GB wired, 20 min per run), log on the internal disk, prompt 32 and
8 generated tokens, 1 run:

| Model, disk, setting | Prompt t/s | Generation t/s | Wall time | Max RSS | Max wired |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3-30B-A3B Q4_K_M (17.28 GiB, MoE), external, CPU only (`-dev none -ngl 0`) | 3.02 | 1.24 | 934 s | 8.5 GB | 2.9 GB |
| same, `-ngl 99 -ncmoe 99` (experts on CPU, rest on Metal) | failed | – | 70 s | 12.5 GB | **10.8 GB** |

The `-ncmoe` run failed with `failed to decode prompt batch, res = -3` and wired 10.8 GB although the experts stayed on
the CPU. Metal runs of models bigger than memory were dropped from the spike for this reason; the rest ran CPU only
with the guard at 6 GB wired:

| Model, disk, setting | Prompt t/s | Generation t/s | Wall time | Max RSS | Max wired |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3-32B Q4_K_M (18.40 GiB, dense), external, CPU only | 0.32 | not reached | 1202 s (time limit) | 13.2 GB | 1.9 GB |
| Qwen3-30B-A3B Q4_K_M (MoE), internal, CPU only | 3.12 | 1.50 | 124 s | 12.7 GB | 1.8 GB |
| Qwen3-32B Q4_K_M (dense), internal, CPU only | 0.28 | not reached | 1202 s (time limit) | 13.6 GB | 1.8 GB |

The internal runs followed right after copying the files (`cp`, 37 GB in 1:40 min), so part of each file was still in
the page cache; the shorter wall time of the internal MoE run (124 s vs. 934 s) is not the disk alone. Not measured:
a cold internal run (needs `sudo purge` or a reboot).

Conclusions for a 16 GB Mac:

- A MoE model bigger than memory runs from the SSD on the CPU at about 1.2–1.5 tokens/s generation: usable for short
  answers, slow for chat.
  (Superseded 2026-11-06: with llama.cpp's weight repacking switched off the same model runs at 6.66 tokens/s, see
  "Streaming a model bigger than memory: llama.cpp's weight repacking" below.)
- A dense model bigger than memory is not usable (prompt 0.3 t/s, no generated token within 20 min).
- Never hand a model bigger than memory to Metal, not even partly (`-ncmoe`): it wires almost all memory.

Rule for the app: Rule for the app: never offload more layers to Metal than fit
into the working set (`recommendedMaxWorkingSetSize` minus KV cache and reserve); the rest stays on the CPU (mmap).

A first attempt at 13:53 (Qwen3-32B, `-ngl 99`, prompt 32: 0.25 t/s) is void: a VulKara test and a second copy of the
benchmark ran at the same time (swap 39.7 GB).


## Speculative decoding without a draft model (n-gram), 2026-11-05

Mac mini M4 16 GB, llama.cpp b12131, Ministral 3 8B Instruct Q4_K_M on Metal, context 8192, temperature 0, seed 1, six
tasks each once per mode, the server restarted per mode (no answer remembered from an earlier run). Tokens per second
of the answer; drafts accepted of proposed; "=" the answer is the same as without, "≠" it is not.

| Task | none | ngram-mod | ngram-map-k | ngram-cache |
|---|---|---|---|---|
| Java refactor | 18.0 | 18.0 = | 17.4 (5/96) = | 21.9 (64/206) ≠ |
| Python, new | 19.2 | 18.4 = | 18.0 = | 18.3 (51/425) ≠ |
| SQL change | 19.4 | 18.7 = | 18.0 = | 24.8 (35/88) = |
| JSON extract | 19.3 | 18.6 = | 18.0 = | 18.5 (26/195) = |
| Summary (German) | 19.4 | 19.1 = | 18.0 = | 21.1 (41/192) ≠ |
| Free text (German) | 19.3 | 18.3 = | 18.0 = | 18.0 (11/257) ≠ |
| **all** | **19.1** | **18.4** | **17.9** | **19.4** |

- ngram-mod and ngram-map-k found hardly anything to propose and cost 4–6 %.
- ngram-cache was faster where answers repeat the prompt (SQL +28 %, Java +22 %), slower elsewhere, +1.6 % in all.
- ngram-cache gave other answers in four of six tasks at temperature 0, from an early point on (e.g. character 113 of
  367 in the summary: "Netzkosten und Biomassepreise" against "Netzentgelte und Biomassekosten"). Whether that comes
  from the different arithmetic of checking several tokens at once or from a flaw of the method is **not settled**.
- First run (same prompt twice): ngram-simple 13 tokens/s instead of 19; ngram-mod 89 tokens/s only because it had
  kept the identical answer of the run before.

## Streaming a model bigger than memory: llama.cpp's weight repacking, 2026-11-06

Mac mini M4 16 GB, llama.cpp b12131 `llama-server --device none -ngl 0 -c 4096`, Qwen3-30B-A3B Q4_K_M (18.5 GB, MoE)
on the external USB SSD (APFS volume disk5 on the physical disk4), 64 tokens generated; reads counted over 10 s while
it answered (vm_stat Pageins/Swapins/Swapouts, iostat).

| | repacking on (llama.cpp's default) | `--no-repack` |
| --- | ---: | ---: |
| loaded after | 109 s | 30 s |
| generation | 2.89 tokens/s | 6.66 tokens/s |
| prompt | 0.87 tokens/s | 1.25 tokens/s |
| read from the model file (Pageins) | 0 MB/s | 205 MB/s |
| external SSD (disk4) | 0 MB/s | 195 MB/s |
| internal SSD (disk0) | 412 MB/s | 0.4 MB/s |
| swap in / out | 218 / 213 MB/s | 0 / 0 MB/s |
| phys_footprint / RSS | 18 GB / 4.7 GB | 489 MB / 12.4 GB |

With repacking llama.cpp copies the weights into memory of its own (for the CPU's kernels): they are no longer a mapped
file, and macOS swaps them to the internal SSD, which then writes about 210 MB/s while the model answers. The model's
own drive is not read at all. Without repacking the weights stay mapped and are read from the drive they are on, with no
swap, at 2.3 times the speed. The earlier read rates "from the internal SSD" (overview of loaded models, 2026-11-06)
were the swap. The spike's 1.24–1.5 tokens/s (llama-bench, prompt 32, 8 tokens) are not comparable with these
(llama-server, 64 tokens).

## gpt-oss-20b and the Harmony format, 2026-11-06

Mac mini M4 16 GB, okAI-helper's server, llama.cpp b12131, `ggml-org/gpt-oss-20b-GGUF` MXFP4 (12.11 GB, MoE, 3.6 B
active): the plan streams it on the CPU (needs 12.15 GB, Metal's share is 11.8 GB), so with `--no-repack`.

| Test | Result |
| --- | --- |
| answer with thinking | content `391`, thinking apart in `reasoning_content`, no raw Harmony tokens (`<\|channel\|>` …); 21.9 tokens/s |
| `chat_template_kwargs.reasoning_effort` | low: 69 characters of thinking, 38 tokens; high: 472 characters, 149 tokens |
| tools | `finish_reason: tool_calls`, `get_weather({"city":"Berlin"})`; the answer after the tool result is right |
| streaming | 51 events, content and thinking apart, no raw tokens |

llama.cpp renders and parses Harmony itself: OpenAI's Harmony library is not needed for GGUF. Not tested: gpt-oss on MLX.

## Speech: speech recognition (STT) and speech output (TTS), 2026-11-06

Mac mini M4 16 GB. Test audio: FLEURS dev ([google/fleurs](https://huggingface.co/datasets/google/fleurs), CC BY 4.0),
the first 120 clips each in German (24 min) and English (19 min), read speech, 1 to 35 s per clip. Every clip is sent on
its own (as in push-to-talk); the first clip is a warm-up and not counted. Error rate (WER/CER, jiwer 4.0.0) against the raw
transcription, both in lower case without punctuation. Digits and spelled-out numbers count as different words for
every engine. Whisper got the language (`de`/`en`); Parakeet detects it itself. Weights came from the page cache (not cold).
Memory: `/usr/bin/time -l` peak footprint, whisper.cpp via `footprint` on the server process.

| Engine, model | RTF de / en | median per clip | WER de / en | CER de / en | peak memory | load |
| --- | --- | --- | --- | --- | --- | --- |
| whisper.cpp v1.9.5 (Metal, own build), large-v3-turbo q8_0 (874 MB), `whisper-server` | 0.083 / 0.102 | 0.99 s | 4.8 / 5.0 % | 1.5 / 2.2 % | 1.1 GB | 0.4 s |
| mlx-whisper 0.4.3, large-v3-turbo (1.6 GB) | 0.078 / 0.093 | 0.92 s | 4.6 / 5.1 % | 1.1 / 2.2 % | 3.4–4.0 GB | 1.6 s |
| parakeet-mlx 0.7.0, parakeet-tdt-0.6b-v3 (2.5 GB, bf16 in memory) | **0.024 / 0.025** | **0.26 s** | 4.8 / 6.3 % | 1.5 / 2.4 % | 12.4 GB; **3.0 GB** with `mx.set_cache_limit(512 MB)`, 2.5 GB with 0 | 0.1 s |

RTF = compute time / audio length (0.024: one minute of speech in 1.4 s). Parakeet's MLX peak was only 2.1–2.7 GB
(`mx.get_peak_memory`); the rest of the 12.4 GB was MLX's buffer cache. A cache limit of 512 MB keeps the speed (RTF
0.024/0.026) and the same text; 0 costs 20–25 % speed.

TTS, Piper 1.8.0 (onnxruntime 1.31.1, CPU), 10 sentences from FLEURS per language:

| Voice | RTF | load | peak memory | round trip WER (whisper.cpp / mlx-whisper / parakeet) |
| --- | --- | --- | --- | --- |
| de_DE-thorsten-medium (63 MB, CC0) | 0.021 | 0.8 s | 0.49 GB | 4.5 / 5.0 / 3.5 % |
| en_US-kristin-medium (64 MB, public domain) | 0.021 | 0.8 s | 0.49 GB | 4.0 / 4.5 / 8.1 % |

Round trip = Piper speaks the sentence, the STT engine writes it down again (how understandable the voice is).

Notes: whisper.cpp publishes no macOS programs, only an xcframework ([release b5454](https://github.com/ggml-org/whisper.cpp/releases/tag/b5454)).
The build takes 24 s on the mini with Homebrew's cmake. `whisper-server` has `--inference-path`, so an OpenAI-style path
is possible. mlx-whisper pulls in torch (132 MB). parakeet-mlx has no prompt, but it can boost a word list (`boost.words`, only with beam decoding; the measurements
above used greedy decoding; beam and boosting are measured below); it also has `transcribe_stream` for live text. Not tested: the user's own voice and microphone, a cold start.

### Built into the app: the gateway's /v1/audio/transcriptions, 2026-11-06

Test DMG on the Mac mini, the first 20 FLEURS dev clips per language sent with curl to the app's gateway (port 1235, with
the server key), **no language given**. Time per clip includes curl and the gateway; the first clip includes loading
the model. Word list (prompt): `Kubernetes, Photosynthese, Mitochondrien, Quantenmechanik` (words FLEURS does not contain:
this measures what the list costs, not what it gains).

| Engine | prompt | WER de / en | median per clip | first clip |
| --- | --- | --- | --- | --- |
| whisper.cpp (`-l auto`) | – | 3.2 / 3.8 % | 1.98 s | 6.9 s |
| whisper.cpp (`-l auto`) | word list | 3.5 / 4.0 % | 1.96 s | 2.6 s |
| Parakeet, greedy | – | 4.6 / 5.7 % | 0.33 s | 0.4 s |
| Parakeet, beam (`patience=2`) with the boosted words | word list | 4.6 / 5.5 % | 0.82 s | 1.3 s |

Whisper's language detection found German and English on every clip. Parakeet's beam with a word list costs 2.5× the
time of greedy decoding.

parakeet-mlx's beam (`Beam()`, beam_size 5, patience 1) cut the last word on a Piper sentence (`… und Quantenmech`), with
or without boosted words; it stops once 5 hypotheses finish. `patience=2.0` keeps the word; on the 40 FLEURS clips it
gives the same WER and time as patience 1 (beam with boosted words, direct in Python: 4.6 / 5.5 %, median 0.70 / 0.65 s;
greedy 4.6 / 5.7 %, 0.26 / 0.25 s). The app's server uses patience 2.

The app's own path (IPC `speech:transcribe`, a Piper WAV of a sentence with Kubernetes, Mitochondrien and Quantenmechanik):
both engines wrote all three words without a list. With the profile's list whisper.cpp wrote "Kluster" for "Cluster" and
"mitochondrien" in lower case: a whisper prompt steers the style as well, so a list is worth it only for words the engine
gets wrong without it (one sentence, not measured over many). With patience 2 Parakeet wrote the whole sentence with
the list too.

whisper-server v1.9.5 has no key, answers every origin (`Access-Control-Allow-Origin: *`) and has `POST /load` (loads
any model file by path). The app starts it with a secret `--request-path` (new per start, prefixed to every path):
without it `/`, `/health`, `/load` and the inference path answer 404 (checked on the mini).

## Embeddings with llama-server: bge-m3, 2026-11-06

Mac mini M4 16 GB, llama.cpp b9660, `gpustack/bge-m3-GGUF` Q8_0 (0.63 GB), `-c 8192 --jinja -ngl 999`, German Markdown
from `plans/` cut by bge-m3's own tokenizer (`/tokenize`, `/detokenize`).

| Start | 302 tokens | 702 | 1502 | 3002 | 10 × 1000 in one request | RSS | wired over baseline (peak) |
|---|---|---|---|---|---|---|---|
| as the app started it (no `--embeddings`) | 501 | 501 | 501 | 501 | 501 | 0.76 GB | – |
| `--embeddings` (ub 512) | 0.20 s | 500 | 500 | 500 | 500 | 1.06 GB | – |
| `--embeddings -b 2048 -ub 2048` | 0.10 s | 0.22 s | 0.52 s | 500 | 3.0 s | 2.7 GB | +0.33 GB |
| `--embeddings -b 8192 -ub 8192` | 0.10 s | 0.22 s | 0.52 s | 1.25 s | 3.2 s | 4.7 GB | +0.74 GB |

An encoder takes each input in one micro-batch: the 500 says "input (702 tokens) is too large to process. increase the
physical batch size". About 3,100-3,300 tokens/s for ten 1000-token inputs. The app now starts embedding models with
`--embeddings -b N -ub N`, N the context, at most the trained one. The memory plan counted 1.9 GB for bge-m3 at 8192
(weights, KV cache, 0.5 GB compute) while the process holds 4.62 GiB, little of it wired. It now counts an encoder's
compute buffer as 0.75 GiB + 0.35 MiB per micro-batch token (fitted to the two runs: 1.32 GiB at 2048, 3.28 GiB at
8192, after weights 0.59 GiB and KV cache 0.75 GiB), 4.89 GiB for bge-m3 at 8192.

## MoE experts streamed into a fixed RAM cache (PoC tools/moestream), 2026-11-07

Mac mini M4 16 GB, Qwen3-30B-A3B Q4_K_M (17.28 GiB, 48 layers, 128 experts, 8 per token) on the external USB SSD
(/Volumes/2TB_FangX), `tools/moestream/moestream.m` built on the mini: the non-expert weights (0.93 GiB) read into
memory once, the experts per layer in an LRU cache of fixed size, each miss read with `pread` (three slabs per expert,
in parallel). It reads only (no matmul), so its tokens/s are the ceiling the SSD allows; the routing is synthetic
(uniform: worst case; skew: Zipf over a fixed order per layer), so the hit rates are not the model's. 64 tokens per
run, "warm" = the second half. Checked first: self-test (synthetic GGUF: offsets, LRU order, slab bytes) and 864 slabs
of the real file byte for byte against mmap, with and without F_NOCACHE: all equal.

| Cache | Reads | Routing | Hit rate | Read per token | SSD read | Tokens/s (ceiling) | Footprint | Page cache during the run |
| ---: | --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 7.93 GiB (61 slots) | F_NOCACHE | uniform | 47.5 % | 0.575 GB | 0.46 GB/s | 0.80 | 8.93 GiB | 2.65 → 2.51 GiB (does not grow) |
| 8.97 GiB (69 slots) | F_NOCACHE | uniform | 53.7 % | 0.508 GB | 0.46 GB/s | 0.91 | 9.97 GiB | 2.51 → 1.85 GiB |
| 7.93 GiB | F_NOCACHE | skew | 77.5 % | 0.247 GB | 0.46 GB/s | 1.85 | 8.93 GiB | 1.85 → 1.89 GiB |
| 8.97 GiB | F_NOCACHE | skew | 81.4 % | 0.204 GB | 0.45 GB/s | 2.23 | 9.97 GiB | 1.89 → 1.86 GiB |
| 7.93 GiB | page cache | uniform | 47.5 % | 0.575 GB | 0.45 GB/s | 0.78 | 8.93 GiB | 1.86 → max 5.60 GiB |
| 8.97 GiB | page cache | uniform | 53.7 % | 0.508 GB | 0.21 GB/s | 0.41 | 9.97 GiB | 3.86 → max 5.52 GiB |
| 7.93 GiB | page cache | skew | 77.5 % | 0.247 GB | 0.42 GB/s | 1.68 | 8.93 GiB | 3.18 → max 5.57 GiB |
| 8.97 GiB | page cache | skew | 81.4 % | 0.204 GB | 0.41 GB/s | 2.02 | 9.97 GiB | 4.13 → max 5.66 GiB |
| 7.93 GiB as a Metal buffer | F_NOCACHE | uniform | 47.5 % | 0.575 GB | 0.46 GB/s | 0.80 | 8.97 GiB | wired 1.62 → 9.67 GiB |

- With F_NOCACHE the memory is exactly the cache plus the resident weights (8.93 GiB for 8 GB), the page cache does not
  grow: about 6 GB stay for the context and macOS. Without it the page cache grows by up to 3.7 GiB on top and the
  reads got slower (0.21 GB/s once); F_NOCACHE is the better choice.
- 1 GiB is too small for this model: 8 experts in each of 48 layers need about 1.06 GB (2.77 MB per slot and layer).
- A cache of 8.97 GiB as one Metal buffer was refused (`newBufferWithLength` nil; 7.93 GiB worked). The Metal buffer
  wires the whole cache (+8.05 GiB wired), the guard (11 GiB) did not trigger. Why 8.97 GiB fails is open (a limit per
  buffer?).
- The external SSD gives 0.46 GB/s with these reads: at 0.2–0.6 GB per token that is 0.8–2.2 tokens/s before any
  compute. The same model with mmap (`--no-repack`, page cache ~12 GB) generated 6.66 tokens/s on 2026-11-06, so the
  real routing hits far more than the synthetic one (6.66 tokens/s at 0.2 GB/s is about 30 MB per token). Open: the
  model's real hit rate in a cache of 8 GB (needs the router's choices: llama.cpp PR #25294 or a trace), the internal
  SSD (not tested: 25 GB free for an 18.5 GB file).
- llama.cpp PR #25294 measured: see below.

### The same with llama.cpp PR #25294 (`--moe-stream-cache`), 2026-11-07

PR head 1248fd8 (unmerged), built with `tools/moestream/llama-pr25294-fnocache.patch` (macOS has no O_DIRECT: the
patch opens the streamed file with F_NOCACHE; without it `--moe-stream-direct` falls back to buffered reads on macOS),
`-DLLAMA_OPENSSL=OFF -DCMAKE_OSX_DEPLOYMENT_TARGET=14.0` (the first build linked Homebrew's OpenSSL and did not start on
the mini). `llama-server -c 4096 --no-warmup`, the same model and SSD, one prompt (18 tokens), 64 tokens at
temperature 0; RSS and system wired sampled every 0.5 s, a guard kills the server above 11 GiB wired.

| Run | Generation | Prompt | Max RSS | Max wired | Answer |
| --- | ---: | ---: | ---: | ---: | --- |
| mmap, CPU, `--no-repack` (no streaming) | 5.66 / 5.88 tokens/s (2 runs) | 1.01 / 0.91 | 11.96 GiB | 1.68 GiB | A |
| stream, 8 GiB cache, F_NOCACHE, CPU, `--no-repack` | **6.38 tokens/s** | 1.74 | **8.18 GiB** | 1.67 GiB | A (identical) |
| stream, 8 GiB, F_NOCACHE, CPU (repacking on) | 4.67 | 1.13 | 8.85 GiB | 1.71 GiB | B |
| stream, 9 GiB, F_NOCACHE, CPU (repacking on) | 5.61 | 1.13 | 10.41 GiB | 1.71 GiB | B |
| stream, 8 GiB, page cache, CPU (repacking on) | 4.87 | 1.15 | 6.48 GiB + page cache | 1.70 GiB | B |
| stream, 8 GiB, F_NOCACHE, Metal `-ngl 99` | 4.70 | 1.11 | 9.57 GiB | **10.99 GiB** | C |
| stream, 9 GiB, F_NOCACHE, Metal | stopped by the guard at 11.57 GiB wired while loading | | | | – |
| stream, 1 GiB | refused: "need an expert cache of at least 3*n_expert_used slots (have 8, need 24)"; with `-b 1 -ub 1` `GGML_ASSERT(n_outputs_max <= cparams.n_outputs_max)` | | | | – |

- Streamed into 8 GiB the model answered faster than with mmap (6.38 vs 5.66–5.88 tokens/s) with 3.8 GiB less
  memory — **corrected in round 4: that run came right after an mmap run of the same file, whose pages were still in
  the page cache (F_NOCACHE does not evict pages already cached); from a cold page cache it gave 2.50 tokens/s. The other external runs of this table did not record the page cache
  and may be partly warm too (the tool's buffered runs before them left up to 5.6 GiB of this file cached).**
  The answer is the same text as mmap's (SHA-1 of the content equal). Repacking costs here as with mmap
  (2026-11-06): 4.67 tokens/s; its answer B differs from A but is the same in all repacked runs (other CPU kernels,
  not the streaming).
- Metal brings nothing (4.70 tokens/s, the SSD is the limit) and wires the cache: 10.99 GiB with 8 GiB, 9 GiB went
  over the guard. Streaming stays on the CPU.
- 1 GiB does not work with this PR; at least 24 slots per layer (~3.2 GB for this model) at the default batch size.
- Not shown in the log (INFO level hidden): whether F_NOCACHE was active; the fallback warning did not appear.

### Round 3: internal SSD, a long prompt, gpt-oss-20b (PR #25294, CPU, `--no-repack`), 2026-11-07

Same build and harness, 64 tokens at temperature 0; "long" = 466 prompt tokens. Page cache = file-backed pages
(vm_stat) at the start and at most during the run. Order: the streamed runs before mmap (mmap fills the page cache).

| Model, SSD, prompt | Run | Generation | Prompt | Max RSS | Page cache start → max | Answer |
| --- | --- | ---: | ---: | ---: | --- | --- |
| Qwen3-30B-A3B, internal, short | stream 8 GiB | **15.31** | 4.68 | 9.33 GiB | 10.64 → 10.64 GiB | same |
| | mmap | 11.60 | 2.44 | 11.45 GiB | 2.22 → 12.61 GiB | same |
| Qwen3-30B-A3B, internal, long | stream 8 GiB | 9.59 | 17.04 | 9.48 GiB | 2.22 → 2.29 GiB | same |
| | mmap | 9.38 | 19.11 | 11.87 GiB | 12.57 → 12.59 GiB | same |
| Qwen3-30B-A3B, external, long | stream 8 GiB | 2.98 | 11.55 | 9.29 GiB | 12.53 → 12.53 GiB | same |
| | mmap | 4.58 | 8.90 | 11.90 GiB | 3.17 → 12.53 GiB | same |
| gpt-oss-20b MXFP4 (12.1 GB, fits), internal | stream 4 GiB | 7.07 | 4.14 | **5.36 GiB** | 12.65 → 12.65 GiB | same |
| | stream 8 GiB | 18.55 | 5.98 | 9.73 GiB | 6.80 → 6.93 GiB | same |
| | mmap | **26.56** | **40.07** | 11.51 GiB | 2.85 → 12.35 GiB | same |

- F_NOCACHE works with the patch: in every streamed run the page cache does not grow (at most +0.13 GiB), with mmap it
  fills to ~12.5 GiB. The answers are identical within each prompt and model (SHA-1 of the content).
- From the internal SSD streaming into 8 GiB beats mmap for the model bigger than memory: 15.31 vs 11.60 tokens/s
  (short prompt), 9.59 vs 9.38 (long), with 2.1–2.4 GiB less memory; the long prompt's prefill is slightly slower
  (17.0 vs 19.1 tokens/s).
- From the external SSD with the long prompt mmap was faster (4.58 vs 2.98 tokens/s generation), with the short prompt
  streaming (6.38 vs 5.66, round 2). Why is open (mmap had ~12.5 GiB of page cache against the 8 GiB cache; the PR's
  eviction after a long prefill?).
- A model that fits in memory loses with streaming: gpt-oss-20b 26.56 → 18.55 tokens/s (8 GiB) and the prompt 40 → 6
  tokens/s. What it gains is memory: with 4 GiB it runs in 5.36 GiB instead of 11.51 (7.07 tokens/s), room for a second
  model or a long context.

### Round 4: why mmap beat streaming from the external SSD (PR #25294, CPU, `--no-repack`), 2026-11-07

Same harness, external SSD, `-lv 3` for the server's own timings; "cold" = the page cache held no pages of this file.

| Run | Prompt | Generated | Generation | Prompt t/s | Max RSS | Page cache start → max |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| stream 8 GiB (repeat of round 3) | 466 | 64 | 3.00 | 11.60 | 9.48 GiB | 12.16 → 12.14 (other file) |
| stream 8 GiB | 466 | 256 | 5.87 | 11.56 | 9.48 GiB | 2.73 → 2.80 |
| stream 9 GiB | 466 | 64 | 3.51 | 11.00 | 10.26 GiB | 2.66 → 2.73 |
| stream 8 GiB, page cache (no F_NOCACHE) | 466 | 64 | 3.00 | 11.71 | 6.60 GiB | 1.93 → 7.04 |
| stream 8 GiB, short prompt, cold | 17 | 64 | 2.50 | 0.58 | 8.57 GiB | 3.92 → 4.99 |
| mmap, cold | 466 | 64 | 4.33 | 8.70 | 11.83 GiB | 3.73 → 12.65 |
| mmap, warm (right after) | 466 | 64 | 3.52 | 8.80 | 11.72 GiB | 12.51 → 12.66 |
| mmap | 466 | 256 | 7.92 | 5.46 | 11.35 GiB | 12.13 → 12.38 |

- No riddle in the streaming itself: both ways warm up during the first tokens (stream 3.00 → 5.87, mmap 4.33 → 7.92
  tokens/s with 256 instead of 64 tokens), and mmap stays about 1.35–1.45 times faster from this drive. With a slow
  drive (0.46 GB/s) the size of the cache decides: mmap uses ~12 GiB of page cache, the stream 8 GiB (9 GiB: +17 %).
- Round 2's "faster than mmap from the external SSD" was a warm page cache (see the correction there). From the
  internal SSD (round 3, both cold for their file) streaming was ahead: 15.31 vs 11.60 tokens/s. Single runs vary by up
  to ±20 % (mmap 4.33 / 3.52), so differences below that are noise.
- Prefill of a long prompt: the stream is faster (11.6 vs 8.7 tokens/s).
- F_NOCACHE costs no speed (3.00 both) and keeps 5 GiB of page cache from growing.
- Not stats from the PR (`print_stats` hit rates): the server did not print them at `-lv 3`.

### Round 5: llama-stream inside the app (test DMG 3e6d968+, Mac mini M4 16 GB), 2026-11-07

The app's own llama-stream (tools/build_llama_stream.sh: PR head 1248fd8 + the F_NOCACHE patch, static, without the web
UI) packaged in the test DMG, setting "expert cache" on, Qwen3-30B-A3B Q4_K_M from the internal SSD, context 8192,
one chat of 64–110 tokens through the app (`chat:send`), then a small model loaded beside it. Memory sampled every
second; wired before the load 1.95 GiB.

| Expert cache | Plan (need) | Generation t/s | Max RSS llama-stream | Max wired | Small model beside it |
| ---: | ---: | ---: | ---: | ---: | --- |
| 8 GB | 10.75 GiB | 14.06 | 8.47 GiB | 2.12 GiB | Qwen3-Embedding-0.6B (plan 5.0 GiB): does not fit, the stream goes (right) |
| 6 GB | 8.75 GiB | 11.79 | 7.68 GiB | 2.08 GiB | Qwen3-0.6B MLX (plan 4.3 GiB): 0.07 GB over the budget, the stream goes (right) |
| 5 GB | 7.75 GiB | 9.16 | 6.79 GiB | 2.10 GiB | Qwen3-0.6B MLX: both stay loaded |

- The app starts llama-stream with `--device none -ngl 0 --no-repack --moe-stream-cache N --moe-stream-direct
  --no-warmup` (seen in `ps`); nothing goes to Metal (wired +0.17 GiB at most).
- The plan's need is above the measured RSS by about 1–2 GiB (the KV cache of 8192 tokens is counted in full): safe.
- A model with a fixed cache shares the Mac by the budget like a model on the CPU; mapped from the file it still runs
  alone. Speed falls with the cache: 8 GB 14.1, 6 GB 11.8, 5 GB 9.2 tokens/s (single runs, ±20 %).

### Round 6: cache hit rates and a long session (Mac mini M4 16 GB), 2026-11-07

Qwen3-30B-A3B Q4_K_M from the internal SSD, CPU (`--device none -ngl 0 --no-repack --no-warmup --moe-stream-direct`),
context 8192, temperature 0. llama-server never prints the PR's cache statistics; only `llama-completion` does
(`common_perf_print`), and only at `-lv 4`, because common/log.cpp shows library INFO messages at trace verbosity. So the
hit rates come from `llama-completion` built from the same tree (PR head 1248fd8 + F_NOCACHE), 256 tokens, one prompt.

| Expert cache | Generation t/s | Hit rate | Misses (of which cold) | Load stall | Preloads ready on arrival |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 5 GB | 8.92 | 85.65 % | 14409 (4423) | 20.8 s of 33.0 s | 439 of 1796 |
| 6 GB | 11.21 | 89.66 % | 10380 (4423) | 15.0 s of 27.0 s | 719 of 1608 |
| 8 GB | 16.56 | 94.29 % | 5738 (4423) | 7.6 s of 19.5 s | 28 of 1232 |

- The 4423 cold misses are the first touch of every expert used; at 8 GB three quarters of all misses are those, at
  5 GB the cache keeps throwing experts out (10 000 misses after the first touch).
- The PR's preloading helps little at 8 GB (28 of 1232 ready in time).

Long session: the app's llama-stream (runtimes/llama-stream, `--moe-stream-cache 8`), 12 requests in a row on different
topics (history, code, chess, biology, networking, literature, medicine, grammar, finance, astronomy), 128 tokens each,
no prompt cache:

- Generation 10.99 (the code question) to 22.50 tokens/s, no decline over the session; the first question asked again
  as the 12th: 17.57 instead of 16.61 tokens/s (with changing topics little of the start stays in the cache).
- Max RSS 9.74 GiB (one request: 8.47–8.77 GiB), wired 2.07 GiB; the plan counts 8 + 1.5 GB + KV + 0.5 GB. Whether RSS
  keeps growing in sessions longer than 12 requests is not measured.

### Round 7: cold start after `sudo purge` (Mac mini M4 16 GB), 2026-11-07

The page cache emptied by `sudo purge` (file-backed pages 0.61–0.75 GiB before the start), then the app's llama-stream
with 8 GB of cache, two requests (128 tokens), then the same binary without streaming (mmap). The stream reads past the
page cache (F_NOCACHE), so mmap after it still starts nearly cold (0.74–1.82 GiB cached). Two cold runs; two more runs
right after them were warm (12 GiB cached) and are listed for comparison.

| Run | Load | 1st request t/s | 2nd request t/s | Max RSS | Page cache after |
| --- | ---: | ---: | ---: | ---: | ---: |
| stream 8 GB, cold (2 runs) | 2–3 s | 15.39 / 15.46 | 18.05 / 18.25 | 9.73 GiB | 0.74 / 1.82 GiB |
| mmap, nearly cold (2 runs) | 14 s | 6.35 / 14.29 | 22.99 / 33.59 | 11.88 / 12.01 GiB | 11.98 / 12.32 GiB |
| stream 8 GB, page cache warm | 1 s | 14.97 / 15.54 | 18.39 / 19.05 | 8.77 GiB | 3.4–3.5 GiB |
| mmap, page cache warm | 13–14 s | 13.70 / 14.08 | 33.20 / 33.57 | 12.04 GiB | 12.0–12.2 GiB |

- The stream does not care whether the page cache is cold or warm: 15 then 18 tokens/s either way, ready in 1–3 s.
- mmap needs 14 s to load and is slow on the first request when cold (6.35 tokens/s in one run); once the page cache
  holds 12 GiB of the file it reaches 33 tokens/s, almost twice the stream with 8 GB of cache, but takes all free memory.
- So: the stream wins on a cold start and when memory is needed for something else (fixed 9–10 GiB instead of 12 GiB);
  a model used alone and often answers faster mapped once the page cache is warm.

### Round 8: a long prompt with the model alone (Mac mini M4 16 GB), 2026-11-07

Qwen3-30B-A3B Q4_K_M from the internal SSD, the app's llama-stream binary, context 8192, a prompt of 5980 tokens
(110 sentences on MoE topics, then "summarize"), 128 tokens, no prompt cache, two requests per run. Is mmap still ahead
when the KV cache and the page cache compete for memory?

| Run | Load | Prompt t/s | Generation t/s | Wall per request | Max RSS | Page cache after |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| stream 8 GB | 2 s | 15.95 / 15.93 | 8.04 / 8.74 | 391 s | 9.48 GiB | 2.01 GiB |
| mmap (cache filling) | 14 s | 36.47 / 37.09 | 6.95 / 6.70 | 181 s | 11.92 GiB | 11.74 GiB |
| mmap (cache warm) | 9 s | 36.89 / 37.20 | 7.07 / 6.78 | 180 s | 11.93 GiB | 11.73 GiB |

- With a long prompt mmap is over twice as fast end to end: the prompt runs at 37 against 16 tokens/s (a batch of
  prompt tokens touches nearly every expert, which the stream has to read through its 8 GB cache again and again).
- Generation at 6000 tokens of context is slightly faster streamed (8.0–8.7 against 6.7–7.1 tokens/s).

### Round 9: a second MoE model bigger than memory, GLM-4.7-Flash (Mac mini M4 16 GB), 2026-11-07

unsloth/GLM-4.7-Flash-GGUF Q4_K_M (18.3 GB, MIT, revision 0d32489, SHA-256 checked) on the internal SSD. llama-stream
(PR head 1248fd8) runs it without changes. Hit rates with `llama-completion -lv 4` (256 tokens), then the app's binary,
short prompt, 128 tokens, two requests per run:

| Expert cache | Generation t/s | Hit rate | Misses (of which cold) | Load stall |
| ---: | ---: | ---: | ---: | ---: |
| 6 GB | 9.27 | 84.72 % | 7377 (2563) | 17.4 s of 31.4 s |
| 8 GB | 11.54 | 90.28 % | 4693 (2563) | 11.4 s of 26.3 s |

| Run | Load | 1st request t/s | 2nd request t/s | Max RSS | Page cache after |
| --- | ---: | ---: | ---: | ---: | ---: |
| stream 8 GB | 2 s | 11.27 | 14.74 | 9.52 GiB | 2.87 GiB |
| mmap (cache filling) | 15 s | 9.49 | 10.77 | 12.02 GiB | 12.48 GiB |
| mmap (cache warm) | 10 s | 8.89 | 11.28 | 11.87 GiB | 12.21 GiB |

- Unlike Qwen3-30B-A3B, GLM-4.7-Flash streamed stays ahead of mmap even with the page cache warm (14.7 against 11.3
  tokens/s), in 2.5 GiB less memory. Its hit rate at 8 GB is lower (90 against 94 %).
- So whether mmap or the stream is faster for a model alone depends on the model and the prompt length; no simple rule
  by the pool (plans/MOE_STREAMING_PLAN.md, proposal 2) holds. Answers were not compared with mmap in this round.

### Round 10: 40 requests in a row, and GLM-4.7-Flash's answers streamed against mapped (Mac mini M4 16 GB), 2026-11-08

The app's llama-stream binary, context 8192, 128 tokens per request, temperature 0, no prompt cache.

- Qwen3-30B-A3B, 8 GB of cache, 40 requests on 20 topics (each topic twice): RSS after each request grows by about
  0.01 GiB per request up to 9.03 GiB (request 21–23), then falls back to 8.54–8.78 GiB and stays at 8.78 GiB for the
  last 10 requests; generation 12.85–21.16 tokens/s, the second pass of every topic within ±0.6 tokens/s of the first
  (binary search 13.42 / 13.41, TCP 12.98 / 12.85, plate tectonics 21.16 / 21.14). No growth without bound, no slowdown.
- GLM-4.7-Flash Q4_K_M, three prompts (MoE in English, a Python function, a German grammar question): the same answer
  streamed (cache 8 GB) and mapped, SHA-1 of the text equal for all three; streamed 7.36–10.93, mapped 5.75–8.46 tokens/s.

### Round 11: the prompt streamed and the ubatch size, model on the external SSD (Mac mini M4 16 GB), 2026-12-10

Qwen/Qwen3-30B-A3B-GGUF Q4_K_M (18.56 GB, Apache-2.0, revision e4d4baf, SHA-256 0d003f66…a8f5 checked) on the FangX USB
SSD, the test DMG's llama-stream (PR head 1248fd8), context 8192, CPU only (`--device none -ngl 0 --no-repack`), a prompt
of 6167 tokens (230 generated sentences on MoE topics, then "summarize"; not round 8's text), 64 tokens, temperature 0,
no prompt cache, one request per run. Question: is the slow streamed prompt (round 8) the cache read again for every
ubatch, so that bigger ubatches would close the gap?

| Run | Prompt t/s | Generation t/s | Wall | Max RSS |
| --- | ---: | ---: | ---: | ---: |
| stream 8 GB, `-b 2048 -ub 512` (the app's default) | 13.39 | 3.67 | 478 s | 9.43 GiB |
| stream 8 GB, `-b 2048 -ub 2048` | 15.15 | 3.56 | 425 s | 9.13 GiB |
| stream 8 GB, `-b 4096 -ub 4096` | 15.60 | 3.26 | 415 s | 9.08 GiB |
| mmap, `-b 2048 -ub 512` | 19.40 | 2.81 | 341 s | 11.11 GiB |
| mmap, `-b 2048 -ub 2048` | 22.14 | 2.74 | 302 s | 10.71 GiB |

- Bigger ubatches help the stream only a little (+13 % at 2048, +16 % at 4096: about the ±20 % single runs vary by) and
  help mmap as much (+14 %): the gap stays (stream about 0.7× mmap for the prompt). The cache read per ubatch is not
  the main cost; open why (hit rates during the prompt would need `llama-completion -lv 4`).
- Generation streamed stays ahead (3.3–3.7 against 2.7–2.8 t/s at 6000 tokens of context, USB SSD) with 1.6–2 GiB less
  memory. Result: no change to the app's arguments.
- Caveat: the second mmap run came right after the first, its page cache warm (part of its +14 %).

Check against round 4 (same day, 15:07–15:22): a short prompt (472 tokens), 256 tokens, two requests per run, before
each run 20+ GB of other files read so the page cache held no pages of the model (about 11 GiB of other files):

| Run | Prompt t/s (1st / 2nd) | Generation t/s (1st / 2nd) | Max RSS | Page cache after |
| --- | ---: | ---: | ---: | ---: |
| stream 8 GB | 13.02 / 14.93 | 6.48 / 7.72 | 8.96 GiB | 2.24 GiB |
| mmap | 9.39 / 12.27 | 6.07 / 5.60 | 10.78 GiB | 11.68 GiB |
| stream 8 GB, again | 12.81 / 14.77 | 6.55 / 7.61 | 9.54 GiB | 2.16 GiB |
| mmap, again | 9.56 / 12.01 | 3.33 / 5.23 | 10.83 GiB | 11.54 GiB |

- With the page cache full of other files the stream wins from the external SSD too (generation 6.5–7.7 against
  3.3–6.1, prompt 13–15 against 9–12 t/s), with 1–2 GiB less memory. Round 4 had mmap ahead with an almost empty page
  cache (3.7 GiB): which one wins depends on what else the Mac keeps in memory. The app now streams from external
  drives too when the expert cache is set (user's choice 2026-12-10).


## Guard monitor, step 0: per-process sources without root (Mac mini M4 16 GB), 2026-11-08

plans/MONITOR_PLAN.md step 0. tools/probe/okai-probe.c (`proc_pid_rusage(RUSAGE_INFO_V4)`, built with clang, arm64,
macOS 14) and `ioreg`, sampled once a second while llama-stream answered: Ministral 3 8B Q4_K_M on Metal (`-ngl 999`,
19.89 tokens/s) and Qwen3-30B-A3B streamed with 8 GB of cache (17.77 tokens/s).

- **CPU per process**: `ri_user_time + ri_system_time` are mach time units, not ns: times `mach_timebase_info`
  (125/3 on the M2 and the M4) they equal `ps -o time` (0.62 s against 0:00.62). Metal engine 2–3 % of one core while it
  generates, the streamed one 331–371 %.
- **Disk per process**: `ri_diskio_bytesread` per second against `iostat -I disk0` of the whole drive while streaming:
  1708 / 1766, 1672 / 1670, 920 / 858, 577 / 587, 522 / 538 MB/s — within a few percent (the drive also serves other
  processes). Metal engine after loading: 0 MB/s.
- **GPU per process**: `ioreg -r -c IOGPUDeviceUserClient -l -w0`, one block per Metal client (`AGXDeviceUserClient`);
  in a block `"AppUsage"` comes before `"IOUserClientCreator" = "pid N, name"`, so a parser has to pair them per block
  (the first parser paired line by line and found 0). `accumulatedGPUTime` is in ns: +2.162 s of GPU time in 2.216 s
  (`lastSubmittedTime` +2.216 s) = 97.5 %, while "Device Utilization %" showed 98.
- **Memory**: `ri_phys_footprint` of the Metal engine 0.64 GiB against RSS 5.41 GiB (the weights live in Metal buffers,
  as engine_stats.ts notes); streamed: footprint 9.30 GiB, RSS 9.05 GiB.
- **Cost per sample** (mean, ms): probe 7–10, GPU clients (ioreg) 19–25, "Device Utilization %" (ioreg) 21–24, ps 8–11,
  iostat 11–15. One monitor tick with probe + GPU clients + utilization ≈ 50 ms, mostly process starts.

## Guard monitor, step 1: okai-probe in the app (Mac mini M4 16 GB), 2026-11-08

plans/MONITOR_PLAN.md step 1. The test DMG (okai-probe in Resources/runtimes/probe), `engines:stats` read once a second
over the devtools port while the model answered; beside it on the mini once a second `ps -o %cpu,rss`, `iostat -I disk0`
and "Device Utilization %".

- **Ministral 3 8B Q4_K_M on Metal**: CPU 23–29 % (ps 24.5–28.9), GPU 89–100 %, mean about 96 (utilization 96–98),
  resident 7.37 GB (ps RSS 7 200 976 KB = 7.37 GB), footprint 2.23 GB, read 0–0.15 MB/s once loaded.
- **Qwen3-30B-A3B Q4_K_M streamed (mapped: the test profile has the expert cache off)**: CPU 52 % while reading the
  prompt, 366–397 % while generating (ps 361–400), GPU 0, read 528–585 MB/s at the start (iostat 501–589), then
  6–56 MB/s (iostat 6.5–51); resident 12.3–12.4 GB (ps 12.0–12.1 GB), footprint 0.92 GB; 23.4 tokens/s.
- One `engines:stats` call with the probe takes about 14 ms in the app (polled every 1.014 s with a 1 s sleep). The first
  call after a model is loaded has no rates (they need a previous sample). The test profile was unchanged afterwards.

## Guard monitor, step 5: two models side by side, streamed, the monitor's cost (Mac mini M4 16 GB), 2026-11-09

plans/MONITOR_PLAN.md step 5, test DMG of 7b8aed7, two runs. `monitor:stats` once a second over the devtools port;
beside it on the mini `top -l 2 -s 1` (CPU of the last second, every process of the app and the engines),
`iostat -I disk0` and "Device Utilization %". A streamed model runs alone by design (pool_plan.ts), so "side by side"
is Ministral 3 8B Q4_K_M on Metal (llama.cpp) with Qwen3-4B 4 bit (MLX). Activity Monitor itself was not read (no
screen recording permission on the mini); its CPU column has the same source as top.

| Phase | Model | CPU app / top | GPU app | GPU sum / device | Tokens/s |
| --- | --- | ---: | ---: | ---: | ---: |
| MLX alone, generating | Qwen3-4B | 15 / 15 % | 92 % | 66.5 / 67.3 % (with the start) | 37.9 |
| llama alone, generating (Qwen3-4B loaded, idle) | Ministral 8B | 56 / ≈ 56 % | 87–94 % | 75.7 / 84.8 % (with the start) | 18.0 |
| both answering | Ministral 8B | 32 / 31 % | 8–9 % | 92.8 / 93.5 % | 13.2 (part of it alone) |
| both answering | Qwen3-4B | 21 / 20 % | 85 % | | 18.7 |
| streamed (mapped), cache warm | Qwen3-30B-A3B | 387 % (last 15 s) | 0 | 0 / 8 % | – |

- CPU per second: the app against top within 1.8–3.4 points for the GPU models, 19 points (about 5 %) while
  streaming, mostly in the warm-up where it climbs by 100 points a second.
- GPU per process: the processes' sum matches the device's utilization (92.8 against 93.5 % with both answering; MLX
  alone 66.5 against 67.3), so mlx-lm's `accumulatedGPUTime` counts correctly. The split between two processes that
  use the GPU at once does not: Ministral got 8–9 % yet kept 13.2 tokens/s (alone it needs 88 % for 18), MLX got 85 %.
- Disk: streamed, the processes' reads match the drive (195.8 against iostat 203.9 MB/s, 700 MB/s in the warm-up).
  The probe also counts reads served from the file cache: MLX's first answer read 680–720 MB/s for 3 s while disk0 read
  3.9 MB/s.
- Memory: llama.cpp's resident (RSS) 7.20–7.40 GB as expected (7.37). MLX keeps its weights in Metal buffers: RSS
  1.2–1.3 GB, footprint 2.76 GB, the "peak memory" of the 2026-11-05 spike 2.9 GB.
- Ministral generating alone with Qwen3-4B loaded beside it: CPU 56 % and 18.0 tokens/s, against 26 % and 19.7 alone
  in memory (step 1, the spike). The cause is not measured.
- The open monitor's cost, models idle, the app's own processes (top): closed 1.8–2.5 %, open 4.0–4.2 %, so about
  1.7 points of one core.


## SteuerLLM (dense 28 B) in own low-bit quants, 2026-11-06 to 2026-11-09

Purpose: to judge whether training a mixture-of-experts model from SteuerLLM would make it streamable on the
mini (as in "MoE experts streamed into a fixed RAM cache" above). The dense quants below are the reference that
such a MoE model would have to reach in quality and speed; no MoE model was trained in these runs.

`windprak/open_steuerllm` (llama architecture, 28.02 B, 48 layers, 8 KV heads, head dim 128), quantized on the M2
24 GB from bf16 with llama.cpp b9660 and an own importance matrix (100 chunks × 512). The mixes keep every sixth
layer (5, 11, … 47) at a higher type (`--tensor-type-file`), token embeddings q4_k, output q6_k. Perplexity: eval.txt,
40 chunks × 512 tokens, CPU; the M2 reference runs (CPU, `-ngl 0`) stop after 16 chunks, so the table gives the
running value at chunk 16 as well. Speed: llama-bench pp512 / tg128, all layers on Metal.

| Quant | Size | PPL 40 chunks | PPL at chunk 16 | pp512 t/s | tg128 t/s |
| --- | --- | --- | --- | --- | --- |
| IQ2_M | 8.92 GiB | 3.153 ± 0.076 | 3.262 | 60.6 | 8.02 |
| mix1: IQ2_S, every 6th layer q4_k | 9.47 GiB | 3.845 ± 0.102 | 4.034 | 59.9 | 7.80 |
| mix2: IQ2_M, every 6th layer q5_k | 10.58 GiB | 3.107 ± 0.074 | 3.173 | 58.4 | 7.35 |
| IQ3_XXS | 10.22 GiB | **2.533 ± 0.052** | 2.605 | 59.5 | 7.95 |
| Q4_K_M (M2 only) | – | – | 2.191 | – | – |
| bf16 (M2 only) | – | – | 2.151 | – | – |

mix1 is worse than plain IQ2_M although it is larger: IQ2_S for the other layers costs more than the q4_k layers win.
IQ3_XXS is the best quant that fits; it is still clearly above Q4_K_M (2.61 against 2.19 at chunk 16).

### SteuerEx answers for the upload (steuerllm.i5.ai.fau.de)

115 questions, question text only, temperature 0, `max_tokens` 4096, llama-server `-fa on -c 7168 -np 1`, KV q8_0.
The scores from the upload are open.

| Quant | Server | Answers | finish | Mean t/s | Longest answer | Largest context |
| --- | --- | --- | --- | --- | --- | --- |
| IQ3_XXS | `-ngl 99` | 115, none empty | 112 stop, 3 length | 7.73 | 4096 (cut) | 5012 |
| mix2-IQ2_M | `-ngl 44 --no-mmap --cache-ram 0` | 115, none empty | 115 stop | 5.55 | 2133 | 4337 |

- mix2 with all layers on Metal: "Insufficient Memory / Compute error" from `-c 5120` on (512 works). Fewer layers alone
  did not help (earlier diagnosis run, its log was not kept); `-ngl 44` and `-ngl 40`, each with `--no-mmap`, run at
  `-c 7168` (diag.log, 2026-11-07). Why fewer layers alone did not help is not proven.
- mix2 the first time (`-ngl 44 --no-mmap`, default `--cache-ram 8192`): llama-server disappeared after 94 answers
  without an error or crash report. Its last log line shows the prompt cache at 70 prompts, 8070 MiB of its 8192 MiB
  limit, on top of the weights read into RAM. Memory exhaustion is likely but not proven (nothing in the system log).
  With `--cache-ram 0` the remaining 21 answers ran through.
- After a server stops, Metal frees its memory a moment later: mix2 started 0.3 s after IQ3_XXS and failed every
  answer with "Insufficient Memory"; the script now waits until the wired memory is under 4 GB.

## Intel Mac: the x64 app, its sandbox and a first speed, 2026-11-23

MacBook Pro 14,1 (2017): Core i5-7360U, 2 cores, 8 GB, Iris Plus 640, macOS 15.8.3 (OpenCore Legacy Patcher; Apple
supports macOS 13 at most on this model, so the result says nothing about Apple's own systems). Test DMG 2f56ca4 (x64),
llama.cpp b9660 macos-x64 installed by the app, unsloth/Qwen3-1.7B-GGUF Q4_K_M (1.1 GB) downloaded by the app, context
8192, on the CPU (the Intel builds have no Metal). A Docker VM of about 2 GB was running beside it.

- The app plans the model `cpu` / `intelCpu`; MLX, Parakeet and the GPU switch are not offered.
- Load: 9.1 s. A short answer: 13.8 tokens/s; about 150 words: 11.2 tokens/s (the app's own figure, one run each, not
  the 3-run average of the other tables).
- Sandbox ("Models without network" on): the guard monitor shows "network blocked" for the engine. The engine's profile
  (`engineProfile` in src/main/netguard.ts), tried with curl on the same Mac: the internet (1.1.1.1) refused (curl 7), a
  name lookup refused (curl 6), another loopback port refused (curl 7), the local network refused (curl 7); without the
  sandbox the same Mac reaches huggingface.co (HTTP 200). The same as on Apple silicon.

### llama-bench on the Intel Mac, 2026-11-23

The same MacBook Pro 14,1 (2017, 2 cores, 8 GB, OCLP). llama.cpp b9660 macos-x64 (`llama-bench -p 512 -n 128 -r 3`,
CPU with Accelerate's BLAS, 2 threads), unsloth's Qwen3 GGUFs (SHA-256 checked):

| Model | Size | Prompt t/s | Generation t/s |
| --- | ---: | ---: | ---: |
| Qwen3 1.7B Q4_K_M | 1.03 GiB | 54.97 ± 3.61 | 15.66 ± 0.92 |
| Qwen3 4B Q4_K_M | 2.32 GiB | 22.78 ± 0.12 | 7.35 ± 0.04 |

Generation falls about in proportion to the file size (memory bandwidth): tokens/s × GiB stays near 16–17 on this Mac.
Newer Intel Macs with more cores are faster; not measured here.

## Just-in-time TTL and cold start (0.5.0), 2026-11-26

Mac mini M4 16 GB, test DMG 97f8e53, a script against the test app's server (with the token). `ttl: 20`: the model was
unloaded after 30 s (the check runs every 30 s); `keep_alive: 0`: unloaded after the answer (gone after 3 s);
`keep_alive: -1`: no unload time; no field: the app's default of 60 min. "Answer only loaded models": 409 for another
model, 200 for the loaded one. Cold start as a stream (nothing loaded): Qwen3-4B-4bit (MLX) sent its first bytes after
1.5 s as the SSE comment `: loading` (one comment) and answered in full; Qwen3-0.6B Q4_K_M (llama.cpp b12131) gave its
first token after 0.56 s (no comment needed). The time to MLX's first token was not captured by the script (open).

## Claude Code over /v1/messages, with and without the attribution block (0.5.2), 2026-11-30

Mac mini M4 16 GB, test DMG 20bd02d, Qwen3-8B Q4_K_M (llama.cpp b12131, context 32768, loaded before the runs), Claude
Code 2.1.326 on another Mac through an SSH tunnel (`ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_MAX_CONTEXT_TOKENS=32768`, an
empty `CLAUDE_CONFIG_DIR`). Two tasks, each in a fresh folder: "Answer only with: Hallo aus okAI" and "Replace the word
alt with neu in notiz.txt" (`--allowedTools Read,Edit`); each with `CLAUDE_CODE_ATTRIBUTION_HEADER=0` and without it,
two rounds. Per request the server log gives the time and the tokens: in Anthropic's format llama-server reports as
`input_tokens` only the prompt tokens it had to compute anew, the cached ones apart (`cache_read_input_tokens`,
llama.cpp b9660 tools/server/server-task.cpp).

| Task | Attribution block | Round 1 | Round 2 |
| --- | --- | --- | --- |
| Hallo | off (`=0`) | 85 s, 1 request, 11,326 new | 91 s, 1 request, 11,326 new |
| Hallo | on (default) | 91 s, 1 request, 11,354 new | 89 s, 1 request, 11,354 new |
| File | off (`=0`) | 563 s, 5 requests, **not changed** | 274 s, 3 requests, changed |
| File | on (default) | 539 s, 5 requests, changed | 375 s, 3 requests, changed |

New tokens of the file task's requests after the first: off 1,405 / 3,114 / 1,448 / 2,964 and 1,503 / 3,126; on 1,501 /
**11,999** / 1,418 / 2,653 and 1,501 / **12,112**. With the block on, one request per task had its whole prompt computed
again (about 12,000 tokens, 109 and 140 s); with it off, never. The first request of every run computes the whole
prompt (about 11,300 tokens, 77–90 s): Claude Code's system prompt names the folder, which differed per run, so nothing
was reused across runs.

Result: `CLAUDE_CODE_ATTRIBUTION_HEADER=0` saves a full recompute of the prompt now and then (about 100 s each on this
Mac); the guide recommends it. Two rounds only: the times scatter much with the model's own path (3 or 5 requests), and
one of eight runs did not change the file (the model answered without editing). The floor is the first request:
about 80 s on a 16 GB Mac mini before Claude Code answers anything.

### The same with Qwen3-14B on an M2 with 24 GB, 2026-11-30

MacBook with Apple M2 and 24 GB, Qwen3-14B Q4_K_M (unsloth, 9.0 GB, SHA-256 checked), llama-server b12131 started
by hand with the app's arguments (`-c 32768 --jinja --cache-ram 2048 -ngl 999`, no window on this Mac, the gateway was
checked on the mini), the same eight runs. Not a quiet machine: other programs ran on it at the same time.

| Task | Attribution block | Round 1 | Round 2 |
| --- | --- | --- | --- |
| Hallo | off (`=0`) | 216 s, 11,312 new | 238 s, 11,312 new |
| Hallo | on (default) | 269 s, 11,340 new | 233 s, 11,340 new |
| File | off (`=0`) | 1,018 s, 5 requests, changed | 714 s, 3 requests, changed |
| File | on (default) | 1,117 s, 3 requests, **not changed** | 970 s, 3 requests, changed |

The prompt runs at about 55 tokens/s here (11,312 tokens in 196–225 s), against about 140 on the mini with the 8B
model. Again, with the block on, one request per file task computed its whole prompt anew (12,145 and 12,129 tokens,
220–243 s); with it off, never. The bigger model did not do the task more reliably (one of four file runs unchanged,
as with the 8B) and was three to four times slower: on a 24 GB M2 a 14B model is no gain for Claude Code.

## The agent in the app's chat (0.6.1), 2026-12-01

Mac mini M4 16 GB, Qwen3-8B Q4_K_M (llama.cpp, context 16384), a test folder on the external SSD with `src/rechner.py`
(`add` subtracts) and a unit test for it; the app driven over its debug port, every confirmation answered by the script.

| Task (test DMG) | Steps | Result | Time |
| --- | --- | --- | --- |
| "Fix the add function in src/rechner.py" (121ab27), 3 runs | `read_file` → `edit_file` → Apply | file right (`return a + b`) 3 of 3 | 54, 64, 70 s |
| a follow-up without tools: "what was the second line before?" (121ab27) | none | `return a - b`, from the steps kept with the answer | – |
| "Run the tests" (fce4d0d) | `list_dir` → `run_command python3 -m unittest discover` → Run | the failing test and the cause (−1 instead of 5) explained right | 85 s |
| "Fetch https://example.com with curl" (fce4d0d) | `run_command curl …` → Run | `Could not resolve host`: the sandbox holds; the model blamed the network, not the sandbox | 38 s |

Before the short note in the system prompt (121ab27: change files with `edit_file`, do not only show the new text) the
same model showed the fix as text in the answer and changed nothing. A folder chosen in the open dialog (`~/Downloads`)
was readable without any further prompt from macOS, also after the app restarted.

## Metal memory beside the weights: compute buffer and the views of big models (memory plan), 2026-12-02

Mac mini M4 16 GB, llama-server b9660 with `-ngl 999 -lv 4` (its memory breakdown), only started and stopped. Metal:
`maxBufferLength` 9534832640 bytes, `recommendedMaxWorkingSetSize` 12713115648 (3/4; the M2 with 24 GB: 14302248960 of
19069665280, also 3/4).

| Model (weights on Metal) | Context | KV | Compute buffer | Beyond model + KV + compute |
| --- | --- | --- | --- | --- |
| Qwen3-8B Q4_K_M (4789 MiB) | 4096 / 8192 / 16384 | 576 / 1152 / 2304 MiB | 92 / 96 / 104 MiB | 0 |
| Ministral-3-8B Q4_K_M (4950 MiB) | 4096 / 16384 | 544 / 2176 MiB | 104 / 116 MiB | 0 |
| Gemma-3-12B QAT Q4_K_XL (7082 MiB) | 4096 / 8192 | 1536 / 1952 MiB | 113 / 118 MiB | 0 |
| SteuerLLM 28B mix2 IQ2_M (10833 MiB), q8_0 KV | 2048 / 4096 | 204 / 408 MiB | 222 / 224 MiB | **525 MiB** |
| the same | 5120 / 7168 | 510 / 714 MiB | 225 / 227 MiB | Insufficient Memory |

Flash attention on or auto made no difference here. The compute buffer stays far under the plan's 0.5 GiB. The 525 MiB
come from Metal's buffer limit: a model bigger than `maxBufferLength` is mapped as views that overlap by its largest
tensor plus one page (llama.cpp ggml-metal-device.m, b9660); SteuerLLM's largest tensor is 525.00 MiB (read from its
tensor list). The memory plan counts this overlap since then.

## Wissensindex search_knowledge (2026-12-03, Mac mini, Test-DMG e5d89f3)

Wissensordner (3 Markdown-Dateien im Index, `knowledge/00_Vorlagen` mit `.no-ai` ausgelassen), bge-m3 Q8_0 der
Testversion (über `/v1/embeddings`, Port 1244), Suche lokal mit `src/main/knowledge.ts`. Das Chat-Modell wurde nicht
geladen: ein anderes Gerät nutzte die Testversion mit Qwen3-4B (MLX), der Agent geht nur mit GGUF.

| Schritt | Ergebnis |
|---|---|
| Erster Aufbau | 12 Abschnitte, 5 Embedding-Aufrufe (12 Texte), 1,9 s in bge-m3, erste Suche 1074 ms |
| Weitere Suche | 140–600 ms (nur die Frage wird eingebettet) |
| „Was muss ich sichern …?“ | Treffer 1: Archiv › Backup (richtig) |
| „Wo lege ich Kochrezepte ab?“ | Treffer 1: Wissen › Ordnerliste mit 06_Rezepte_Haushalt (richtig) |
| „Wie soll ich gescannte Rechnungen benennen?“ | Archiv › Dateinamen erst auf Platz 4 (Vektor allein: Platz 3, Wortsuche zählt „wie“, „ich“ mit); unter den 8 Treffern, die das Modell bekommt |
| „Vorlage Geräte-Steckbrief?“ | kein Treffer aus `00_Vorlagen` (`.no-ai` hält) |

Offen: Antwort mit Qwen3-8B im App-Chat (Werkzeugaufruf, Quellenangabe), größerer Ordner, Speicher neben dem
Chat-Modell; Füllwörter in der Wortsuche erst bei mehr Fragen beurteilen.

### Im App-Chat mit Qwen3-8B (2026-12-03 19:15, Test-DMG 531498c, Profil Wissensassistent)

Qwen3-8B Q4_K_M auf Metal (Kontext 16384), bge-m3 für den Index auf der CPU (Kontext 2048): beide liefen nebeneinander
(RSS 7,5 GB und 1,1 GB), keine Verdrängung mehr (vorher: Qwen3-8B und bge-m3 auf Metal warfen sich gegenseitig hinaus,
der Chat endete mit „fetch failed“).

| Frage | Werkzeug | Antwort | Dauer |
|---|---|---|---|
| „Wie soll ich gescannte Rechnungen benennen?“ | `search_knowledge` (Index neu: 3 Dateien) | richtig, Muster und Beispiel, Abschnitt genannt | 27,0 s (Laden beider Modelle und Index) |
| „Was muss ich sichern, damit nichts verloren geht?“ | `search_knowledge`, Treffer 1 Backup | richtig (Ordner + Konfigurationsordner), dazu weitere Regeln aus derselben Datei | 23,6 s |
| „Wo lege ich Kochrezepte ab?“ | **keines** | falsch: „nicht erwähnt“ (steht in `knowledge/LIESMICH.md`: `06_Rezepte_Haushalt/`) | 3,6 s |

18,3–19,4 Token/s. Ergebnis: Der Weg trägt; ruft das Modell das Werkzeug auf, stimmen Antwort und Quelle. Ein 8B-Modell
lässt das Suchen aber manchmal aus (1 von 3) und antwortet dann aus dem Kopf. Offen: Werkzeugaufruf erzwingen (z. B.
erste Runde mit `tool_choice`) oder größere Modelle messen.

### Mit Werkzeugzwang in der ersten Runde (2026-12-03 21:04, Test-DMG af1ed16)

Gleiche drei Fragen, gleiche Einstellungen, jetzt mit `tool_choice: "required"` in der ersten Runde. Der Index wurde neu
gebaut (17 Dateien, jetzt auch die Text-Fassungen im Archiv).

| Frage | Werkzeug | Antwort | Dauer |
|---|---|---|---|
| Rechnungen benennen | `search_knowledge` | halb richtig: Datum vorn und Quelle `Archive/LIESMICH.md` stimmen, statt „Absender_Titel“ aber „Rechnungsnummer_Beschreibung“, Beispiel aus einem vorhandenen Dateinamen statt der Regel | 54,3 s (Laden beider Modelle und Index) |
| Was sichern | `search_knowledge` (Treffer 1 ein Feuerstätten-Bescheid, Backup-Abschnitt weiter unten) | richtig (Ordner + Konfigurationsordner, Befehl zum Neuaufbau) | 20,8 s |
| Kochrezepte | **`list_dir`** statt `search_knowledge` | falsch: Ordner der obersten Ebene aufgezählt, `knowledge/06_Rezepte_Haushalt/` nicht gefunden; dazu eine Werkzeugliste als `<tools>`-Text in der Antwort | 33,9 s |

16,5–18,9 Token/s, kein Speicherwächter-Eingriff. Ergebnis: Der Zwang wirkt, alle drei Fragen riefen in der ersten Runde
ein Werkzeug auf (vorher 2 von 3). „required“ erzwingt aber nur *irgendein* Werkzeug: bei Frage 3 nahm das Modell
`list_dir` und fand die Antwort nicht. Archiv-Texte (Rechnungen) drängen sich vor die Regeln. Offen: gezielt
`search_knowledge` erzwingen (`tool_choice` mit Funktionsnamen), Treffer aus `knowledge/` bevorzugen, `<tools>`-Text in
der Antwort ausblenden.

### 10 Fragen mit erwarteter Quelle (2026-12-03 23:53, Test-DMG 3c6bcd2)

Jetzt mit Suche allein in Runde 1 (`tool_choice: "required"`, nur `search_knowledge` angeboten), LIESMICH/README zuerst
und Werkzeugliste ausgeblendet. Neben den drei alten Fragen sieben neue, vier davon nach konkreten Belegen (damit sich
zeigt, ob die LIESMICH-Regel Belege verdrängt). „Index neu bauen“ in den Einstellungen: 20 Dateien, 68 Abschnitte,
15,8 s, Anzeige danach richtig.

| # | Frage (erwartete Quelle) | Werkzeug | Ergebnis | Dauer |
|---|---|---|---|---|
| 1 | Rechnungen benennen (Archiv-LIESMICH › Dateinamen) | Suche, Treffer 1 Wissen-LIESMICH | halb: Datum vorn und Ordner richtig, Muster aus einem Beispiel-Dateinamen statt der Regel | 20,2 s |
| 2 | Was sichern (Archiv-LIESMICH › Backup) | Suche, Treffer 1 richtig | richtig | 22,8 s |
| 3 | Kochrezepte (Wissen-LIESMICH) | Suche | halb: erst ein erfundener Ordner, dann richtig `06_Rezepte_Haushalt/` | 35,1 s |
| 4 | Kosten Feuerstättenschau 2025 (Rechnung im Archiv) | **keines** | falsch: Rechnung und Betrag erfunden, Text wiederholt bis zum Kontextende | 400 s |
| 5 | Nächste Feuerstättenschau (Bescheid im Archiv) | **keines** | falsch: Datum und Datei erfunden, wiederholt bis zum Kontextende | 388 s |
| 6 | Ablesedatum Zählerstandserfassung (Beleg im Archiv) | Suche, Treffer 1 der Beleg | richtig, mit Datei | 22,1 s |
| 7–10 | Ordner ausschließen, Vorlage Geräte-Steckbrief, Handbuch ablegen, Bezirksnummer | – | **ungültig**: ab 00:09 holte ein anderes Gerät im Netz über den Server Embeddings; bge-m3 lud dafür auf Metal (Kontext 8192) und verdrängte Qwen3-8B, der Chat brach ab („terminated“, „fetch failed“) | – |

Ergebnis (6 gültige Fragen): 3 richtig oder halb mit Suche, 1 richtig, 2 ohne Suche und erfunden. Der Beleg (Frage 6)
wurde nicht von der LIESMICH-Regel verdrängt. **Ursache für 4 und 5:** In llama.cpp b12131 erlaubt `tool_choice:
"required"` freien Text vor dem Aufruf (`reasoning + optional(content) + tool_calls + end`,
common/chat-auto-parser-generator.cpp Z. 355); schreibt das Modell erst Text, kommt der Aufruf nie. Die
Schleifenbremse griff nicht, weil sich ganze Absätze wiederholten, keine einzelne Zeile. Offen: Suche vor der ersten
Runde durch die App selbst (unabhängig vom Modell), Schleifenbremse für wiederholte Absätze, Fragen 7–10 wiederholen.

### Die App sucht vorher selbst (2026-12-04 00:17, Test-DMG 202edce)

Beim Wissensassistenten sucht die App vor der ersten Runde selbst mit der Frage und gibt dem Modell die Treffer;
`tool_choice` ist entfernt. Dieselben 10 Fragen, unter eigener Mini-Sperre, ohne Last von anderen Geräten (vor jeder
Frage geprüft).

| # | Frage | Treffer 1 | Ergebnis | Dauer |
|---|---|---|---|---|
| 1 | Rechnungen benennen | Wissen-LIESMICH | halb: Datum vorn, Muster sonst erfunden (Regel: `JJJJ-MM-TT_Absender_Titel`) | 33,8 s |
| 2 | Was sichern | Archiv-LIESMICH › Backup | richtig | 16,3 s |
| 3 | Kochrezepte | Wissen-LIESMICH | richtig (`06_Rezepte_Haushalt/`, Quelle genannt) | 16,9 s |
| 4 | Kosten Feuerstättenschau 2025 | Wissen-LIESMICH | halb: Nettosumme mit richtiger Datei, Gesamtbetrag fehlt | 19,1 s |
| 5 | Nächste Feuerstättenschau | Archiv-LIESMICH | richtig (Jahr, Bescheid genannt) | 23,2 s |
| 6 | Ablesedatum Zählerstand | Archiv-LIESMICH | richtig (Datum, Datei genannt) | 16,4 s |
| 7 | Ordner von der KI ausschließen | Archiv-LIESMICH › Regeln | richtig (`.no-ai`) | 22,7 s |
| 8 | Felder der Vorlage Geräte-Steckbrief | Wissen-LIESMICH | falsch: Felder und Datei erfunden (`00_Vorlagen/Geraet-Steckbrief.md`) | 25,7 s |
| 9 | Handbuch ablegen | Wissen-LIESMICH | richtig (`03_Handbuecher/`) | 15,5 s |
| 10 | Bezirksnummer Schornsteinfeger | Archiv-LIESMICH | richtig (Bezirksnummer, Bescheid genannt) | 16,5 s |

7 richtig, 2 halb, 1 falsch (vorher von 6 gültigen: 2 richtig, 2 halb, 2 erfunden); jede Antwort mit Suche, keine
Schleife, 15,5–33,8 s, 15,9–17,9 Token/s. Auffällig: Treffer 1 ist bei allen Fragen eine LIESMICH, auch bei den
Belegfragen. Der Bonus gilt bei jedem Treffer nach Wörtern, und Füllwörter der ganzen Frage („die“, „bei“, „von“)
treffen fast immer. Die Belege standen weiter unten in den 8 Treffern und reichten bei 4, 5, 6 und 10; bei Frage 8 fehlte
die Vorlage. Offen: Bonus nur bei einem Treffer ohne Füllwörter, Gesamtbetrag statt Netto.

### LIESMICH-Bonus nur unter den ersten 3 (2026-12-04 00:30, Test-DMG 98c88b9)

Dieselben 10 Fragen; der Bonus gilt nur noch für LIESMICH-Abschnitte unter den ersten 3 nach Wörtern oder Bedeutung.

| # | Treffer 1 | Ergebnis | Dauer |
|---|---|---|---|
| 1 Rechnungen benennen | Wissen-LIESMICH | halb: Datum vorn, sonst „Rechnungsnummer_Beschreibung“ statt `Absender_Titel` | 29,8 s |
| 2 Was sichern | Archiv-LIESMICH › Backup | richtig | 18,1 s |
| 3 Kochrezepte | Wissen-LIESMICH | richtig | 16,6 s |
| 4 Kosten Feuerstättenschau | **die Rechnung** | halb: Nettosumme, Gesamtbetrag fehlt | 22,1 s |
| 5 Nächste Feuerstättenschau | **der Bescheid** | richtig (Jahr) | 20,4 s |
| 6 Ablesedatum | **der Beleg** | richtig | 18,2 s |
| 7 Ordner ausschließen | Archiv-LIESMICH › Regeln | richtig | 22,3 s |
| 8 Vorlage Geräte-Steckbrief | Wissen-LIESMICH | erfunden (siehe unten) | 29,5 s |
| 9 Handbuch ablegen | Wissen-LIESMICH | richtig | 16,2 s |
| 10 Bezirksnummer | **der Bescheid** | richtig (Bezirksnummer) | 20,0 s |

Jetzt stehen bei den Belegfragen die Belege auf Platz 1, bei den Regelfragen die LIESMICH. 7 richtig, 2 halb, 1 erfunden.
Frage 8 war als Frage falsch gestellt: `knowledge/00_Vorlagen/` enthält eine `.no-ai`, die Vorlage ist also mit Absicht
ausgeschlossen, und der Index hat sie richtig weggelassen. Richtig wäre „steht nicht in deinen Notizen“ gewesen; das
Modell hat Felder und Datei erfunden. Offen: Antwort ohne passenden Treffer („nicht gefunden“ statt erfinden), etwa per
Hinweis im Prompt, dann messen.

#### Warum Frage 1 die Regel nicht findet (2026-12-04 00:45, nur Suche, ohne Modell)

Rangliste für „Wie soll ich gescannte Rechnungen benennen?“ mit dem echten Index (68 Abschnitte, bge-m3), lokal
nachgerechnet in drei Fassungen: ohne Bonus, Bonus bei jedem Treffer, Bonus nur unter den ersten 3. Der Abschnitt mit
der Regel (`Archive/LIESMICH.md › … › Dateinamen`, 313 Zeichen) ist in **keiner** Fassung unter den 8 Treffern: nach
Bedeutung Platz 12 (Kosinus 0,475, Platz 1: 0,545), nach Wörtern kein Treffer (er sagt „Dateinamen“, die Frage
„benennen“ und „Rechnungen“). Der Bonus kann ihn also nicht heben; die Grenze „Platz 1–3“ ändert für Frage 1 nichts.
Auf Platz 2 stand die Einleitung derselben LIESMICH, `read_file` hätte die Regel geliefert; das Modell las nicht nach.
Bekannte Grenze der Grenze: eine Regel, die wegen vieler Belege mit denselben Wörtern erst ab Platz 4 kommt, bekommt
keinen Vorrang mehr. Offen: kurze Abschnitte einer Datei zusammen liefern (Nachbarn eines Treffers derselben
LIESMICH) oder mehr Treffer, dann messen.

### Gespräch mit Rückfragen (2026-12-04 08:01, Test-DMG 29340a2 und 0cebe96)

Pflichtprüfung vor 0.7.0 (Hinweis eines Neben-Agenten): ein Gespräch im Chat-Fenster, Wissensassistent, Qwen3-8B,
Wissensordner: „Wann ist die nächste Feuerstättenschau?“ → „Und was hat die letzte gekostet?“ → „Wer hat sie
gemacht?“ → „danke“.

| Runde | 29340a2: Suchwort → Treffer 1 | 0cebe96: Suchwort → Treffer 1 | Antwort (beide) |
|---|---|---|---|
| 1 | die Frage → Bescheid | gleich | richtig (Jahr), 63,1 / 55,5 s |
| 2 | „Und was hat die letzte gekostet?“ → Archiv-LIESMICH | gleich | richtig (Bruttobetrag), 46,5 / 52,5 s |
| 3 | „Wer hat sie gemacht?“ → Versicherungsbrief | **mit Frage davor** → Bescheid | richtig (Schornsteinfeger aus Bescheid und Rechnung), 60,0 / 58,5 s |
| 4 | „danke“ → ein Bestätigungsschreiben, 30,0 s | **keine Suche**, 13,5 s | höfliche Antwort |

Prompt je Runde (29340a2): 4047 → 4938 → 6071 → 7132 Token, gut 1000 Token mehr je Runde, weil die Treffer im Verlauf
bleiben; bei 16k Kontext reicht das für etwa 12 Runden. Ergebnis: Rückfragen tragen, weil die Treffer der früheren
Runden im Verlauf stehen. Seit 0cebe96 sucht die App eine kurze Rückfrage (unter 6 Wörtern) mit der Frage davor und
„danke“/„ok“ (bis 2 Wörter ohne „?“) gar nicht. Offen: ältere Treffer im Verlauf kürzen, wenn das Gespräch lang wird.

### Reranker in der Wissenssuche (2026-12-04 08:21, Test-DMG 56d38cb)

Versuch: die besten 30 Treffer der Suche mit dem Reranker der Bibliothek (`mradermacher/slide-bge-reranker-v2-m3`
Q8_0, GGUF ohne Pooling-Eintrag, erkannt am Namen) auf der CPU neu ordnen, die besten 8 behalten. Erster Lauf
(a29434f): jede Anfrage HTTP 501, weil der Reranker ohne `--rerank` startete (behoben in 56d38cb). Zweiter Lauf, dieselben
10 Fragen: Qwen3-8B (Metal), bge-m3 und Reranker (beide CPU) passten nebeneinander.

| | ohne Reranker (98c88b9) | mit Reranker (56d38cb) |
|---|---|---|
| richtig / halb / falsch | 7 / 2 / 1 | 6 / 2 / 2 |
| Suche je Frage | ~0,1 s | 8,3–13,3 s |
| Frage 2 „Was sichern?“ | richtig (Archiv-LIESMICH › Backup vorn) | **falsch**: Treffer 1 Feuerstättenbescheid, das Modell erfand eine allgemeine Backup-Liste |
| Frage 3 „Kochrezepte“ | Treffer 1 Wissen-LIESMICH | Treffer 1 Feuerstättenbescheid (Antwort trotzdem richtig) |

Ergebnis: Mit diesem Reranker wird die Suche schlechter und langsamer; die Regeln der LIESMICH verlieren gegen Belege.
Die Wissenssuche nutzt deshalb **keinen** Reranker (zurückgenommen); `POST /v1/rerank` bleibt im Server. Offen: ein
anderes Reranker-Modell (z. B. das volle bge-reranker-v2-m3) messen, bevor die Suche wieder einen nutzt.

### Zweiter Reranker: Qwen3-Reranker-0.6B (2026-12-04 09:50–10:06)

Modell `ggml-org/Qwen3-Reranker-0.6B-Q8_0-GGUF` (639 MB, SHA-256 22c9979c… wie bei Hugging Face; Pooling „rank“ im GGUF,
erkannt als Reranker), dieselben 10 Fragen mit Qwen3-8B, bge-m3 auf der CPU, beste 30 Treffer neu geordnet, 8 behalten.
Lauf A mit Test-DMG 56d38cb (Reranker auf der CPU, Kontext 2048), Lauf B mit einem Versuchszweig (Reranker auf Metal,
Kontext 8192, jeder Abschnitt auf 1500 Zeichen gekürzt; nicht in `main`).

| | ohne Reranker (98c88b9) | slide-bge, CPU | Qwen3-Reranker, CPU (A) | Qwen3-Reranker, Metal (B) |
|---|---|---|---|---|
| richtig / halb / falsch | 7 / 2 / 1 | 6 / 2 / 2 | **9 / 0 / 1** | 8 / 1 / 1 |
| Suche je Frage | ~0,1 s | 8,3–13,3 s | 16,7–30,3 s | 8,1–11,3 s |
| Frage 1 Dateinamen | halb (Muster aus Beispiel) | halb | **richtig** (`JJJJ-MM-TT_Absender_Titel.pdf`) | richtig |
| Frage 4 Kosten | halb (nur netto) | halb | **richtig** (netto + MwSt. = brutto) | richtig |
| Frage 8 Vorlage (liegt in `.no-ai`) | erfunden | erfunden | erfunden | erfunden |
| Frage 9 Handbuch | `03_Handbuecher/` | richtig | richtig | halb: `80_Wissen/Handbuecher/` aus der Archiv-LIESMICH |
| Frage 10 | richtig | richtig | richtig, aber Reranker **HTTP 500** („Context size has been exceeded“: 4 Paare teilen sich 2048 Token) | richtig |

Auf der CPU schafft der Reranker die 30 Paare nur langsam. Auf Metal verdrängen sich auf 16 GB drei Modelle bei jeder
Frage gegenseitig (Engine-Log: bge-m3 verdrängt den Reranker, der Reranker verdrängt Qwen3-8B, Qwen3-8B verdrängt bge-m3),
deshalb bleibt es bei 8–11 s; das Laden des Rerankers selbst dauert 0,3 s.
Ergebnis: Qwen3-Reranker-0.6B macht die Antworten messbar besser (2 halbe → richtig), kostet auf dem 16-GB-Mini aber
8–30 s je Suche. Die Suche bleibt vorerst ohne Reranker; wenn er kommt, dann mit Kontext ≥ 8192 und gekürzten Abschnitten.


### Ältere Treffer im Verlauf gekürzt (2026-12-04 10:24, Test-DMG 1328fcc)

Gespräch mit dem Wissensassistenten (Qwen3-8B, Arbeitsordner mit Archiv): vier aufeinander aufbauende Fragen und „danke“.
Werkzeug-Ergebnisse früherer Fragen gehen nur noch mit ihren ersten 400 Zeichen an das Modell.

| Frage | Antwort | Verlauf ans Modell ohne Kürzung | mit Kürzung |
|---|---|---|---|
| Wann ist die nächste Feuerstättenschau? | richtig (Jahr) | 41 Zeichen | 41 Zeichen |
| Und was hat die letzte gekostet? | richtig (Bruttobetrag) | 2 440 | 866 |
| Wer hat sie gemacht? | richtig (Name des Schornsteinfegers) | 4 849 | 1 701 |
| Welche Bezirksnummer hat er? | richtig (Bezirksnummer) | 7 324 | 2 602 |
| danke | keine Suche, kurze Antwort | 9 699 | 3 403 |

Ergebnis: Jede Suche bringt dem Verlauf statt rund 2 400 nur noch rund 800 Zeichen dazu, also etwa zwei Drittel weniger.
Die Rückfragen bleiben richtig, weil die App für sie neu sucht und dabei die vorige Frage mitnimmt.

### Prüfwerkzeug und „nicht gefunden“ (2026-12-04 10:30–10:37, Test-DMG ebc3c5d)

`tools/knowledge_eval.ts` mit bge-m3 der Testversion, dieselben 10 Fragen und 3 Fragen, die die Notizen nicht
beantworten (Schuhgröße, Geburtstag des Hundes, Gehalt), dazu Frage 8 (Vorlage liegt in einem `.no-ai`-Ordner):
Recall@1 89 %, @3 100 %, @8 100 %. Höchste Ähnlichkeit unter den 8 Treffern: bei Fragen mit Antwort mindestens 0,501,
bei Fragen ohne Antwort höchstens 0,446 (beim ersten Treffer allein 0,458 gegen 0,437, zu knapp). Daraus die Schwelle
0,47 (nur für bge-m3): liegt sie darunter, sagt die Suche dem Modell, die Treffer passten nur lose.

Mit Qwen3-8B im Chat:

| | 98c88b9 | ebc3c5d |
|---|---|---|
| 10 Fragen richtig / halb / falsch | 7 / 2 / 1 | **9 / 1 / 0** (Frage 1 halb: Muster aus einem Beispiel statt der Regel) |
| Frage 8 Vorlage | erfunden | „in den Notizen nicht erwähnt“ |
| 3 Fragen ohne Antwort | – | alle drei „keine Informationen“ |
| Suche je Frage | ~0,1 s | ~0,1–0,4 s |

### Normalisierung der Embeddings (2026-12-04 10:44, Test-DMG 2c8b8cf)

`/v1/embeddings` der App (llama-server b12131, `--embeddings`), zwei deutsche Sätze: gpustack/bge-m3-GGUF Q8_0 und
Qwen/Qwen3-Embedding-0.6B-GGUF Q8_0 geben je 1024 Werte mit der euklidischen Länge 1,000000 zurück. Die Vektoren sind
also schon normalisiert; Skalarprodukt und Kosinus sind gleich, weder die App noch ein Client (Paperless) muss nachrechnen.

### Werkzeuge mit MLX-Modellen (2026-12-04 10:46–10:50, Test-DMG 2c8b8cf)

Über den Server der App (mlx-lm 0.32.2 bzw. mlx-vlm-Server für Ministral 3 und Qwen3.5), gestreamt wie der Chat-Agent,
drei Werkzeuge (`search_knowledge`, `read_file`, `list_dir`), Denken aus, je drei Aufgaben:

| Modell (MLX, 4 Bit) | richtiges Werkzeug aufgerufen | Zeit bis zum Aufruf | Antwort aus dem Werkzeug-Ergebnis |
|---|---|---|---|
| Qwen3-4B | 3 / 3 | 0,9–9,3 s (erste mit Laden) | richtig, Datei genannt (8,9 s) |
| Ministral-3-8B-Instruct-2512 | 3 / 3 | 1,7–14,6 s | richtig, Datei genannt (15,2 s) |
| Qwen3.5-9B | 3 / 3 | 3,3–21,6 s | richtig, Datei genannt (22,6 s) |

Die Aufrufe kommen als echte `tool_calls` im Stream; einmal setzte Ministral den Ordnernamen vor den Pfad
(`Wissensordner/LIESMICH.md`), das beantwortet das Werkzeug mit einem Fehler und das Modell versucht es neu. Ergebnis:
Der Arbeitsordner gilt jetzt auch für MLX-Modelle.

## Guard after switching MLX models, 2026-12-10 (Mac mini M4 16 GB, mlx-vlm 0.8.4)

Ministral-3-8B (MLX) ↔ Qwen3.5-9B-MLX-4bit, each with a picture: the first load after every switch was stopped by the
guard ("wired 9268 MB over 8348 MB", "10123 MB over 8348 MB", "8983 MB over 8635 MB"), the second ran. Before each
stop the pool logged "wired 1880–2209 MB not down to 0 MB after unloading". An idle MLX model is hardly wired: mlx-vlm
and mlx-lm raise the wired limit only while they answer (`wired_limit`), so wired stood at about macOS's own 1.9–2.2 GB
before the unload. The pool's target "reading − half the freed budget" came to 0 and the baseline lost macOS's share:
each next model had about 2 GB less room than planned. Now the target subtracts at most what the engines held above
the baseline (`unloadTarget`, src/main/pool.ts). The MLX → GGUF stop of the same day before (wired 9178 > 7950 MB,
1935 MB left) has the same cause.
Fixed in two steps: the target subtracts only what was held above the baseline, and the baseline is read before
the unload (unloading the last engine stopped the guard, which cleared it). Check with the fix: Ministral → Qwen3.5 →
Ministral → Qwen3.5 (MLX) → Ministral Q4_K_M (GGUF), each with a picture: all five answered, no guard stop.

## Knowledge index split into parts, 2026-12-14 (MacBook Pro 13" M2 24 GB, synthetic notes)

5000 notes of 4 sections (120 words each, a vocabulary of 3000 words), a stand-in embedding with 1024 random
dimensions, a direct run of `KnowledgeIndex` under Node 26 (review 0.7.0, finding 2).

| | one file (before) | list + one file per note (after) |
|---|---|---|
| first build | 1.2 s | 2.1 s (5000 files written) |
| search, warm | 550–700 ms | 135–140 ms (first search 400 ms) |
| new object (as after a restart), load and search | 0.67 s | 0.73 s |
| Settings (`indexInfo`) | parses the whole index | 3 ms, list 374 KB |
| one note changed, then search | whole index written again | 270 ms, one part written |

The rest of a search is the cosine over all vectors and BM25 over the sections' words, both now from memory.

## Knowledge index in the app, 2026-12-17 (Mac mini M4 16 GB, test build 522354c)

Synthetic notes on the external SSD: 300 notes of 3 sections (900 sections), bge-m3 Q8_0 through the app's server, and
5000 notes by word only. The app: "Rebuild index" (`agent:reindex`) in the packaged test build; the rest a direct run of
`KnowledgeIndex` of the same commit under Node 26 (embedding model loaded already).

| | result |
|---|---|
| app, rebuild 300 notes with vectors | 63 s (model loaded on the CPU first), main process 207 → 224 MB, index 5.9 MB |
| build 300 notes, model loaded | 26 s, 900 sections embedded |
| search, warm (5 questions) | 20–23 ms (first 106 ms) |
| one note changed (a section added) | 25 ms, 1 section embedded (the other 3 kept their vectors) |
| note unreadable (no rights) | 5 ms, skipped; readable again: read and its new section embedded |
| new object (as after a restart), load and search | 47 ms, only the question embedded |
| 5000 notes by word: build | 1.6 s |
| 5000 notes by word: search, warm | 67–73 ms (first 142 ms) |
| 5000 notes by word: new object, load and search | 247 ms, process 296 MB (heap 104 MB) |

## Qwen4-35B-A3B streamed on 16 GB, 2026-12-19 (Mac mini M4 16 GB, research)

llama-stream ported to llama.cpp b13045 (PR #25294 by hand onto the version that knows Qwen4, llama.cpp PR #33626;
patch on branch versuch/llama-stream-qwen4, tools/moestream/llama-b13045-pr25294-qwen4.patch). Qwen4-35B-A3B Q4_K_M from
ggml-org (3 parts, 33 GB, SHA-256 checked) on the external SSD, the app's stream flags: `--device none -ngl 0
--no-repack --moe-stream-cache 8 --moe-stream-direct --no-warmup`, context 8192, thinking off, streamed requests.

| | Qwen4-35B-A3B Q4_K_M (33 GB) | Qwen3-30B-A3B Q4_K_M (same engine) |
|---|---|---|
| load | 9 s | 5 s |
| fact question (first request) | right, 3.2 tokens/s, first token 10.4 s | right, 4.6 tokens/s, first token 16.5 s |
| ~200 words | 5.3 tokens/s | 11.2 tokens/s |
| tool call, 3 times | read_file with whole JSON arguments 3 of 3, 4.1–6.9 tokens/s (first 27.7 s: the tool prompt's prefill) | 3 of 3, 2.2–4.8 tokens/s |
| second round with a tool result | right answer | right answer |
| max RSS / wired | 7.6 GB / 1.7 GiB | 10.0 GB / 1.8 GiB |

- Qwen4 runs on a 16 GB Mac at twice the memory, streamed; no cut-off tool-call arguments here (the M5 report stays open).
- Qwen3-30B-A3B still runs with the ported engine. Its speeds are not comparable with the 2026-11-07 rounds (other
  prompts, a long-running test app beside it): a like-for-like run against the old binary is still to do.
- Single runs, no repetition: ±20 % as before.

## Qwen4 in the app with llama.cpp b13045, 2026-12-22

Mac mini M4 16 GB, test DMG b5fabf2 (b13045 the default engine, llama-stream on b13045 with the ported PR #25294),
the app's own test profile. The profile had b12131 chosen; without that setting the app installed b13045 by itself at
the start. ggml-org/Qwen4-35B-A3B-GGUF Q4_K_M (3 files, 33 GB) on the external USB SSD, context 8192.

| Model | Engine | Question | Result | Speed |
|---|---|---|---|---|
| Qwen4-35B-A3B | b13045, mmap on the CPU (expert cache off) | capital of France | "Paris" | 3.3 t/s |
| Qwen4-35B-A3B | same, agent | list_dir, then read hallo.txt | 9 steps, file content right, 177 s | |
| Qwen4-35B-A3B | llama-stream, expert cache 8 GB | three sentences | right, 69 s | 3.6 t/s |
| Qwen4-35B-A3B | llama-stream, agent | list_dir | 8 steps, right, 114 s | 3.8 t/s |
| Qwen3-30B-A3B | b13045, mmap on the CPU | three sentences | right | 7.4 t/s |
| Qwen3-30B-A3B | llama-stream, expert cache 8 GB | three sentences | right, 42 s | 6.4 t/s |

The same build, unchanged models: Ministral 3 8B GGUF "Paris", and a red test picture answered "Rot" (mmproj);
Qwen3-8B agent list_dir; Qwen3-0.6B MLX; bge-m3 embeddings (cosine 0.835 for two related sentences); Qwen3 reranker
0.998 for the matching and 0.0 for the other text. The 0.8.0 release (b12131) answered the Qwen4 model with
"unknown pre-tokenizer type: 'qwen4'".

Qwen4 with pictures: ggml-org's mmproj-Qwen4-35B-A3B-Q8_0.gguf (0.61 GB, SHA-256 as on Hugging Face) beside the model
is found by the app (vision); a red 64 × 64 test picture through the app's server answered "Rot", in 67 s on b13045
(mmap) and in 41 s on llama-stream (expert cache 8 GB, `--mmproj` passed to it as well).

Old and new llama-stream, the same questions (llama-server directly, `-c 4096 --device none -ngl 0 --no-repack
--moe-stream-cache 8 --moe-stream-direct --no-warmup`, temperature 0, seed 1, max 200 tokens, `/no_think`),
Qwen3-30B-A3B Q4_K_M on the internal SSD, old first:

| Question | 1248fd8 (0.8.0) | b13045 port | Answers |
|---|---|---|---|
| a lighthouse in three sentences | 4.12 t/s, 102 tokens | 6.53 t/s, 87 tokens | same content, other words |
| five primes above 100 | 3.68 t/s | 3.58 t/s | the same |
| TCP and UDP, short | 5.53 t/s | 5.28 t/s | same content |

The port is as fast; the first question's gain is likely the page cache warmed by the run before (not checked).

Long run in the app, Qwen4 streamed (expert cache 8 GB), context 16384, one chat: "a very long story in ten chapters,
at least 800 words each" took 1411 s, 5393 words in 10 chapters, 6.2 t/s, ended by itself; "chapters 11 to 20" wrote
5220 words in 1901 s (5.1 t/s) until the context was full, and the hint "context full" stood below the answer. No
guard stop, no crash in about 55 minutes.

## Qwen4 with MTP (speculative decoding) on 16 GB, 2026-12-22

Mac mini M4 16 GB, ggml-org/Qwen4-35B-A3B-GGUF Q4_K_M with its mtp-Qwen4-35B-A3B-Q4_0.gguf (1.09 GB, SHA-256 as on
Hugging Face), llama-server directly, `-c 4096 --device none -ngl 0 --no-repack --no-warmup`, MTP with
`-md <mtp> --spec-type draft-mtp`; temperature 0, seed 1, max 200 tokens, thinking off; three questions (lighthouse,
five primes, a Python prime check).

| Engine | Tokens per second | Drafts accepted | RSS |
|---|---|---|---|
| b13045, mmap | 5.23 / 4.36 / 4.72 | – | 10.5 GiB |
| b13045, mmap + MTP | 2.74 / 3.45 / 3.49 | 49/207, 49/63, 131/204 | 10.3 GiB |
| llama-stream, cache 8 GB | 3.43 / 4.11 / 5.39 | – | 6.6 GiB |
| llama-stream + MTP | 2.04 / 1.99 / 2.02 | 47/189, 47/75, 130/204 | 6.4 GiB |

MTP makes Qwen4 slower on a 16 GB Mac, by a third to a half; the answers stay the same. Likely (not shown): a model
read from the SSD is bound by reading experts, and drafts that are thrown away cost reads as well. Not built in; worth
measuring again on a Mac where the model fits in memory.

## How far the context goes on 16 GB, 2026-12-22

Mac mini M4 16 GB, okAI-helper 0.9.0 (release DMG, b13045), the app's own server. Per model and context length: the
memory plan, then one question with the context filled to about 90 % (German filler text), a code word at its start
asked for at its end, temperature 0, thinking off, streamed; wired memory read every 5 s.

| Model | Context | Plan | Filled | Time | Prompt t/s | Code word | Wired peak |
|---|---|---|---|---|---|---|---|
| Ministral 3 8B Q4_K_M GGUF | 16384 | GPU 9.3 GB | 15067 (92 %) | 107 s | 156 | right | 10.2 GiB |
| Ministral 3 8B Q4_K_M GGUF | 32768 | GPU 11.7 GB | 29009 (89 %) | 244 s | 121 | right | 12.5 GiB |
| Ministral 3 8B Q4_K_M GGUF | 65536 | refused (15.6 GB) | | | | | |
| Ministral 3 8B Q4_K_M GGUF, KV q8_0 | 65536 | GPU 12.7 GB | 58514 (89 %) | 799 s | 75 | right | 13.4 GiB |
| Ministral 3 8B Q4_K_M GGUF, KV q8_0 | 131072 | refused (16.2 GB) | | | | | |
| Qwen3-8B Q4_K_M GGUF | 16384 | GPU 8.4 GB | 14781 (90 %) | 101 s | 161 | right | 8.7 GiB |
| Qwen3-8B Q4_K_M GGUF | 32768 | GPU 11.0 GB | 29521 (90 %) | 243 s | 123 | right | 11.3 GiB |
| Qwen3-8B Q4_K_M GGUF | 40960 (trained) | GPU 12.3 GB | 36906 (90 %) | 344 s | 108 | right | 12.6 GiB |
| Qwen3-8B, 110 % | 40960 | | | | | HTTP 400 "exceeds the available context size" | |
| Ministral 3 8B 4bit MLX (vision) | 32768 | GPU 10.3 GB | 30911 (94 %) | 226 s | 145 | right | 12.0 GiB |
| Qwen3.5-9B 4bit MLX | 32768 | GPU 10.4 GB | 28421 (87 %) | 153 s | 205 | right | 11.1 GiB |
| Qwen3.5-9B 4bit MLX | 65536 | refused (15.0 GB) | | | | | |
| Qwen3-4B 4bit MLX | 16384 | GPU 4.9 GB | 14921 (91 %) | 62 s | | right, guard stopped once | 12.5 GiB |
| Qwen3-4B 4bit MLX | 32768 | GPU 7.4 GB | 29529 (90 %) | 151 s | | right, guard stopped once | 8.8 GiB |
| Qwen3-4B 4bit MLX | 40960 | GPU 8.7 GB | | 217 s | | empty answer: Metal "Insufficient Memory" in mlx-lm | 9.9 GiB |
| Qwen4-35B-A3B Q4_K_M, streamed | 32768 | CPU stream | 28433 (87 %) | 717 s | 42 | right | 7.4 GiB |
| Qwen4-35B-A3B | 65536 / 131072 | CPU stream | (not filled: about 30 and 60 minutes of prompt) | | | | |
| Qwen4-35B-A3B | 262144 | refused (contextTooBig) | | | | | |

On 16 GB llama.cpp models reach their plan's limit and answer right at about 90 % of it (Qwen3-8B its trained 40960,
Ministral 32768, 65536 with a q8_0 KV cache); a prompt longer than the context is refused cleanly. MLX does not hold to
the set context (Qwen3-4B answered a prompt of 125 % of 16384 in an earlier run) and needs much more memory for a long
prompt than the plan counts: the guard stopped it, at 40960 Metal ran out and the API got an empty answer. The plan counts
Qwen4's KV cache for all 40 layers, though only every fourth has full attention (config layer_types): likely why it
refuses 262144 (not measured).

## mlx-lm's memory with a long prompt, 2026-12-22

Mac mini M4 16 GB, Qwen3-4B 4bit (2.11 GiB weights). mlx-lm 0.32.2 alone (`generate_step`, `mx.get_peak_memory()`):
3.73 / 4.80 / 5.98 / 7.12 / 8.30 GiB at 8192 / 16384 / 24576 / 32768 / 40960 prompt tokens, the same with a prefill
step of 512 instead of 2048. Its server (the app's runtimes/mlx/server.py, `--prompt-cache-bytes 0`), one request on a
fresh server, wired memory above the 1.67 GiB macOS held before:

| Prompt tokens | Wired above base |
|---|---|
| 9775 | 4.89 GiB |
| 19525 | 7.56 GiB |
| 29275 | 10.16 GiB |
| about 39000 | the server closed the connection (Metal out of memory) |

0.27 MB a token above the weights, 1.85 times the KV cache (0.147 MB a token); prompt concurrency 8 or 1 and a
prefill step of 512 made no difference (12.9 GiB wired at 33025 tokens each). Before, mlx-lm also kept the KV caches of
up to 10 earlier prompts without a size limit (`--prompt-cache-size 10`, no `--prompt-cache-bytes`). The app now
counts 1.85 times the KV cache for MLX, bounds mlx-lm's prompt cache by the plan and refuses a prompt longer than the
planned context. With that Qwen3-4B runs at 32768, and 40960 is refused by the plan instead of crashing.

## The agent with and without its reasoning between tool steps, 2026-12-22

Mac mini M4 16 GB, Qwen3-8B Q4_K_M (b13045) through the app's server, thinking on, temperature 0.6, seed per round,
an own tool loop (list_dir, read_file, search) over a small project of six files, four questions that need two to six
tool calls. A: the assistant's turns sent back with their text only (as the app does), B: with `reasoning_content` as
Qwen advises for tool calls within one question. Three runs each; with the fixed seeds they gave the same results, so
these are four samples per variant.

| | Right | Tool steps | Prompt tokens | Completion tokens |
|---|---|---|---|---|
| A, text only | 9 of 12 | 36 | 19350 | 27129 |
| B, with reasoning | 9 of 12 | 48 | 95208 | 25113 |

The same answers, but B read about five times the prompt tokens and made more tool calls. The app keeps sending the
text only.

