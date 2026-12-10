# NexaloidKhmer

The **Khmer repository** of the Nexaloid tokenizer family. Khmer is written without
spaces, so segmentation is a lexicon problem: this repository holds the corpus
provenance, the frozen evaluation split, the lexicon and the language pack.

General capability stays in `Nexaloid` (core, pack builder, quality gate) and
`NexaloidData` (generic data tools).

## Status

- **Evaluation**: 92 dev + 197 test sentences from Khmer Wikipedia random article
  extracts. The labels are **silver**: `khmercut` 0.2.0 segmentation, not human gold.
- **Lexicon**: 2,853 entries, frequency + length scored, from the same corpus.
- **Pack**: builds for `km` (NFC, no case folding) and passes the L1 gate against the
  silver reference: **boundary F1 0.765** vs the cluster baseline **0.112**
  (error reduction 0.736), merge ratio 0.005.
- **Not released.** A silver reference is not a human gold standard; the pack is a
  pilot until someone reviews the segmentation or a human treebank exists. The pilot
  snapshot is tagged `pilot-v0.1.0`.

## Build and verify

```powershell
cd NexaloidKhmer
python tools/check_repo.py                 # invariants, no native library needed
python tools/build_pack.py --version 0.1.0 # lexicon -> releases/pack-km
python tools/check_release.py --l1         # gate against the silver test split
```

`tools/fetch_corpus.py` refetches the Khmer Wikipedia extracts (it records a SHA-256
for the download); the tracked gold is a frozen subset, so a refetch does not change it.

## Licence

Code: Apache-2.0. The lexicon and pack derive from Khmer Wikipedia (**CC BY-SA 4.0**)
and must carry attribution and share-alike. `khmercut` is Apache-2.0 and contributes
evaluation labels only; it is not shipped. See `NOTICE.md`.
