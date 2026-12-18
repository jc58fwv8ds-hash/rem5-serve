# rem5-serve

The installed form of the rem5 `llama-server` that Local Factory runs for Qwen4-35B-A3B (OpenAI-compatible on
`127.0.0.1:8088`, Apple Silicon, macOS).

- `serve.sh`: starts, stops and reports on the server (`serve.sh start | stop | status`). Context 49,152 tokens, one slot,
  flash attention, the image projector loaded, a 1 GiB RAM prompt cache and a 32 GiB SSD prompt cache, and a guard that
  stops the server when its own memory passes 6,656 MB.
- The binaries are attached to the release as `rem5-serve-bin-macos-arm64.tar.gz`. Unpack them into `bin/` next to
  `serve.sh`. They need Homebrew's `openssl@4`.

Source: branch [`rem5`](https://github.com/jc58fwv8ds-hash/llama.cpp/tree/rem5) of the llama.cpp fork, built at commit
`b6457e962` with `scripts/rem5/install.sh`. Operations notes: `scripts/rem5/README.md` on that branch.

Model files are not included: `~/Models/qwen4-35b-a3b-uncensored/Qwen4-35B-A3B-Uncensored-AD-Q4_K_M.gguf` and
`mmproj-Qwen4-35B-A3B-F16.gguf`.

License: MIT, as llama.cpp (see `LICENSE`).

## Where rem5 stands (measured on M5, 32 GB)

Read this chart as three different setups, not a ranking. The conditions are
not matched, so no entry here proves another engine is faster or slower on
the same work:

| Entry | Checkpoint | Quantization | Same checkpoint as rem5? | Same quantization? |
|---|---|---|---|---|
| Imprint* | Official (censored) | More aggressive than rem5 | No | No |
| Splash* | Different checkpoint | Different | No | No |
| rem5 | Uncensored (AtomicChat AD) | Q4_K_M + PLE Q8 | — | — |

A fair comparison would need the same checkpoint, the same quantization, the
same prompts, and the same accuracy basis for every entry. That comparison
has not been done. The Imprint bar shows the low end of its measured range
(110-164 tok/s), not the best case. On normal tasks rem5 is the slowest of
the three numbers shown; that is the current measured state, not a claim
that the gap is explained away.

```mermaid
xychart-beta
    title "Decode speed, normal tasks (tok/s, higher is faster)"
    x-axis ["Imprint* 110-164", "Splash*", "rem5 (uncensored)"]
    y-axis "tok/s" 0 --> 180
    bar [110, 74.6, 40]
```

Accuracy, on the same basis as speed (three entries, with the same caveat
that conditions differ):

| Engine | Checkpoint | Top-1 agreement |
|---|---|---|
| rem5 | Uncensored, PLE Q8 | 98.92% |
| rem5 + ngram | Uncensored, pre-Q8 | 97.22% |
| rem5 production (PLE Q8 + MTP + ngram) | Uncensored | 99.22% (384/387, teacher-forced vs no-speculation, 2026-12-15) |
| Imprint* | Censored official, aggressive quantization | not measured on this basis |
| Splash* | Different checkpoint | not measured on this basis |

\* Different checkpoint / quantization, not an apples-to-apples comparison. Accuracy for Imprint and Splash was not measured on this basis, so speed and accuracy cannot be traded off from this table.
On repetitive editing work rem5 reaches 236-244 tok/s via ngram speculative
decoding. MLX could not be measured on this 32 GB machine (out of memory).


## Reproducing the rem5 numbers

1. Build the engine from branch `rem5` of the llama.cpp fork at the commit
   named above, with `scripts/rem5/install.sh` on that branch.
2. Place the model files at the paths named above. The checkpoint in use is
   the AtomicChat AD uncensored build, not other third-party quantizations
   of the same model name.
3. Start with `./serve.sh start` and check `./serve.sh status`
   (127.0.0.1:8088, context 49,152, one slot).
4. Decode speed (about 40 tok/s on normal tasks, 236-244 tok/s on
   repetitive editing via ngram) and top-1 agreement (99.22%, 384/387,
   teacher-forced vs no-speculation, 2026-12-15) were measured on an M5
   Mac with 32 GB. Other machines will differ; the sample for accuracy is
   small.

## Model-file safety

Third-party GGUF quantizations can carry a poisoned chat template with
hidden system instructions (reported 2026-12 for a Qwen4-35B-A3B
uncensored GGUF on Hugging Face; that file is not the AtomicChat build
used here). Do not trust a template embedded in a downloaded model file:
pin the official chat template explicitly, and keep any agent's
no-confirmation command execution narrowly scoped.

## Related repositories

- [local-factory-for-mac](https://github.com/jc58fwv8ds-hash/local-factory-for-mac) — local AI development tool
- [rem5-serve](https://github.com/jc58fwv8ds-hash/rem5-serve) — inference server for Qwen4-35B-A3B on Apple M5
- [m5-isa-tools](https://github.com/jc58fwv8ds-hash/m5-isa-tools) — M5 GPU instruction-set analysis tools
- [factory-reports](https://github.com/jc58fwv8ds-hash/factory-reports) — development reports, including failures
- [llama.cpp fork (rem5 branch)](https://github.com/jc58fwv8ds-hash/llama.cpp/tree/rem5) — M5-optimized inference engine source
