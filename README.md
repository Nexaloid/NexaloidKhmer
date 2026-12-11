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
- **Released**: `v0.1.0` (`releases/pack-km`, 2,853 entries). A silver reference is
  not a human gold standard, so this is a pilot release: the pack ships with its
  provenance and gate result, not a gold-quality claim.

## Get the pack

The released pack is a GitHub release, not a package:

```powershell
gh release download v0.1.0 --repo Nexaloid/NexaloidKhmer --pattern "*.zip" --dir pack-km
Expand-Archive pack-km/nexaloid-pack-km-0.1.0.zip -DestinationPath pack-km/0.1.0
```

```python
from nexaloid import Tokenizer

tokenizer = Tokenizer(language="km")
tokenizer.load_language_pack("pack-km/0.1.0")
```

`https://github.com/Nexaloid/NexaloidKhmer/releases/latest/download/nexaloid-pack-km-0.1.0.zip`
always resolves to the newest pack.

## Build and verify

```powershell
cd NexaloidKhmer
python tools/check_repo.py                 # invariants, no native library needed
python tools/build_pack.py --version 0.1.0 # lexicon -> releases/pack-km
python tools/check_release.py              # gate against the silver test split
```

`tools/fetch_corpus.py` refetches the Khmer Wikipedia extracts (it records a SHA-256
for the download); the tracked gold is a frozen subset, so a refetch does not change it.

## Licence

Code: Apache-2.0. The lexicon and pack derive from Khmer Wikipedia (**CC BY-SA 4.0**)
and must carry attribution and share-alike. `khmercut` is Apache-2.0 and contributes
evaluation labels only; it is not shipped. See `NOTICE.md`.
