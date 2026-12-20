# llama-freeweights-build

Standalone build pipeline for mainline [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) **with the [JakeATX/freeweights](https://github.com/JakeATX/freeweights) `--decensor` patch** — zero-retraining runtime refusal-direction projection (`--decensor`, `--decensor-strength`, `--cvec-mode project`) — Ampere (sm_86) **CUDA 12.9 + 13.5** Linux binaries.

This repo holds **no source**. `.github/workflows/autobuild.yml` is home to one workflow:

- **autobuild** — daily poll of **both** upstreams (llama.cpp `master` + freeweights `main`; the patch repo can move independently); when either moves (or on a forced dispatch) it clones both, applies freeweights' own `scripts/apply_to_llama_cpp.sh` (with its `git apply --check` gate), builds `llama-server` + `llama-bench` (sm_86 single `-real` SASS target, same slim CMAKE_ARGS as `llamampere-build`), and publishes a GitHub Release with **bundled** (ships libcudart/libcublas/libcublasLt in `lib/`) and **system** (binaries only) variants per CUDA leg.

`.github/upstream-sha` + `.github/freeweights-sha` track the last published commit pair. A failed build publishes nothing (the last good release stays) and opens one `auto-build` issue; the next green run closes it.

## Usage

```
tar xzf llama-freeweights-<label>-linux-x64-sm86-cuda13.5.tar.gz && cd llama-freeweights-<label>-linux-x64-sm86
./llama-server -m model.gguf --decensor
```

First run for a model extracts the projection map once and caches it to `~/.cache/llama-decensor/<model_hash>.gguf`; subsequent launches load it in milliseconds.

## CUDA matrix

| leg | toolkit | note |
|---|---|---|
| `cuda12.9` | 12.9.2 | slim base image + pinned `*-12-9` components |
| `cuda13.5` | 13.5.1 | slim base image + pinned `*-13-5` components |

Adding a toolkit is one `matrix.include` row.

## Why a separate repo

Same pattern as `llamampere-build`: standalone build repos keep the pipeline independent of the patched projects, and the patch-application step (`git apply --check`) fails loudly in CI if a future llama.cpp master breaks the freeweights patch — the last good release stays published either way.
