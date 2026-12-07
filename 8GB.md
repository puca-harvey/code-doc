# Hardware profile: 8 GB VRAM

Reference card: **NVIDIA GeForce RTX 4060** (8 GB). This page is **derived, not measured** — it was written from VRAM arithmetic and model sizes published by Ollama, on a machine that has a 12 GB card. Treat the layout
below as a starting point and confirm it with `ollama ps` as described in *Verify*.

The general setup — installing Ollama, Continue and Cline, and the keybindings — lives in [`README.md`](README.md). This file only covers what depends on how much VRAM you have.

## The one change that matters

**`deepseek-coder-v2:16b` does not fit.** It is 8.9 GB on disk, which already exceeds the whole card before any KV
cache is allocated. Ollama will either refuse to load it or split it across system RAM, and in the second case tab
completion crawls.

Everything else follows from that: drop to the 7 B model for autocomplete and let it keep the FIM template. There is
no DeepSeek-Coder-V2 tag small enough for 8 GB — the 16 B is the smallest — so autocomplete stays on
`qwen2.5-coder:7b`.

| Model | Size on disk | Fits in 8 GB? | Notes |
| --- | --- | --- | --- |
| `deepseek-coder-v2:16b` | 8.9 GB | **No** | Exceeds the card on its own |
| `qwen2.5-coder:7b` | 4.7 GB | Yes | The `autocomplete` model here |
| `ornith-1.5:35b` | ~22 GB | **No** | Chat; runs with heavy CPU offload — see below |
| `nomic-embed-text-v2-moe:latest` | 957 MB | Yes | Embeddings |

`qwen2.5-coder:7b`: 7.62B parameters, Q4_K_M quantization, Apache 2.0.

## Model set

```powershell
ollama pull qwen2.5-coder:7b               # ~4.7 GB - autocomplete
ollama pull ornith-1.5:35b                 # ~22 GB - chat
ollama pull nomic-embed-text-v2-moe:latest # ~1 GB - embeddings
ollama list                                # verify
```

Budget **~28 GB of disk**. `ornith-1.5:35b` is the one to drop first if space is tight; it is the only locally pulled chat model, but Cline's chat model is set in Cline itself, so point it at a cloud model (see [`MODELS.md`](MODELS.md)) or `qwen2.5-coder:7b` there if you do.

`ornith-1.5:35b` at ~22 GB does not fit this card at all: only a fraction of the weights stays in VRAM and the rest runs
from system RAM, so chat works but generation is slow. Give the chat model a small `contextLength` for that reason —
its KV cache then stays small too — see *Context length* below.

Ollama keeps one model loaded at a time by default and swaps as needed. A 4.7 GB autocomplete model plus a ~22 GB chat model cannot stay resident together, so expect the first token of a chat reply to pause while the chat model loads and then to arrive at CPU-offload speed. That is normal on this card and is not a misconfiguration.

## Edit `config.yaml`

[`continue/config.yaml`](continue/config.yaml) is written for the 12 GB card. Two edits are required:

1. Point the `autocomplete` role at `qwen2.5-coder:7b`.
2. Drop `contextLength` to `4096`, leaving more VRAM for the weights.

```yaml
  - name: Qwen2.5-Coder 7B
    provider: ollama
    model: qwen2.5-coder:7b
    contextLength: 4096
    roles:
      - autocomplete
```

The `ornith-1.5:35b` entry carries `contextLength: 65536` from the 12 GB config. Lower it to `4096` here too — at ~22 GB that model is offloaded on this card anyway, and a smaller KV cache keeps the RAM side of the split manageable.

Do not leave `contextLength` unset on this card. Ollama would then request a large default context on top of the weights, and the KV cache is what tips a marginal fit into offload. That matters more than usual here: `ornith-1.5:35b`
declares a 262144 (256K) native context, so an unset length can ask for a window no 8 GB card could ever hold.

### The 7 B model keeps FIM

This matters, because the 7 B tag is a genuine fill-in-the-middle model, not a cut-down derivative. Ollama ships `qwen2.5-coder:7b` with a native FIM template of its own:

```text
{{- if .Suffix }}<|fim_prefix|>{{ .Prompt }}<|fim_suffix|>{{ .Suffix }}<|fim_middle|>
```

So `autocomplete` keeps working exactly as it does on the larger card — you get real *prefix + suffix* in, and only the middle out, instead of a raw-prompt fallback that runs past the insertion point into prose. Autocomplete quality is lower than the 16 B, but the failure mode of a non-FIM model is avoided entirely.

## Context length

Clear any machine-wide override, for the same reason as on the larger card:

```powershell
# check whether one is set (empty output = not set)
[Environment]::GetEnvironmentVariable("OLLAMA_CONTEXT_LENGTH", "User")

# remove it - config.yaml sets contextLength per model instead
[Environment]::SetEnvironmentVariable("OLLAMA_CONTEXT_LENGTH", $null, "User")
```

## Verify

This is the step that tells you whether the layout above is right, because it is the only one that reports the real split:

```powershell
ollama ps
```

- **100% GPU** — good, tab completion will be fast.
- **A CPU percentage beside the model** — too tight. Drop `contextLength` to `2048`, or unload the chat model with `ollama stop ornith-1.5:35b` and check again.

`ollama ps` lists only *loaded* models, so an empty result just means nothing has been requested yet. Type a few lines in a `.py`/`.ts` file and press `Tab`.

## Cline

Point Cline at `ornith-1.5:35b` for planning, explanation and edits, and expect it to run mostly from system RAM — at ~22 GB it never fits this card. `deepseek-coder-v2:16b` is the better code model, but it will not load here either — see the top of this page — and it does nothing but autocomplete anyway.

Keep **Use Compact Prompt** enabled. On a card this size, context growth is the first thing to push a request into offload.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Ollama "not enough memory" on startup | The 16 B model is configured | Switch `autocomplete` to `qwen2.5-coder:7b` |
| Completions feel sluggish | CPU offload | `ollama ps` shows a CPU split — lower `contextLength` to `2048` |
| Chat is slow to start | Model swap, not a fault | 4.7 GB + ~22 GB cannot stay resident together; this is expected |
| Completion continues into prose | A non-FIM model holds `autocomplete` | Keep `autocomplete` on `qwen2.5-coder:7b`, not the chat model |

## Related

- [`12GB.md`](12GB.md) — the same setup with a card that fits the larger models.
- [Hardware upgrade economics](README.md#hardware-upgrade-economics)
- [`README.md`](README.md) — the general, hardware-independent setup.
