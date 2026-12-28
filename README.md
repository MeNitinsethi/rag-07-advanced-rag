# RAG Series Step 7 — Advanced RAG (New Parts Only)

Query rewriting, grade-retry-abstain and graph/multi-hop retrieval are
already taught in **Core Module 4** (lessons 8, 13 and 14). This step does
not recreate them. It references them and builds only the eight new
techniques, per Section 7 of the series blueprint.

## Start here

1. `lessons/00-start-here-reference-map.md` — which core lessons to reuse.
2. Eight new lessons: HyDE, decomposition, routing, multilingual
   retrieval, conversation-aware retrieval, freshness, SQL plus RAG, and
   when RAG is the wrong tool.

## Build

An advanced retriever over a synthetic multi-collection corpus (13 fictional
documents, 4 collections, 3 language fixtures): mock HyDE, query
decomposition, collection routing, multilingual fixture search, follow-up
rewriting, hash-based incremental re-indexing, SQL plus RAG answers with
SQLite, and abstention.

```bash
python3 -m unittest discover -s tests -v   # 23 tests
python3 src/evaluate.py                    # writes outputs/metrics.json
```

## Measured results (synthetic)

- Mock HyDE: 5/7 top-1 overall, same as plain search — but everyday-word
  questions improve 1/3 to 3/3 while ambiguous "charge" questions fall
  2/2 to 0/2. Slices, not averages, carry the decision.
- Decomposition: 6/6 sub-question parts retrieve the correct top document.
- Routing: 6/6 questions route to the correct first collection.
- Multilingual fixtures: 2/3 same-language top-1 (the Spanish refund
  fixture still loses to the English policy; recorded honestly).
- Follow-ups: 1/3 top-1 raw, 3/3 after rewriting.
- Freshness: unchanged document skipped, changed document updated, stale
  words no longer match, new words do.
- SQL plus RAG: 3/3 cases correct, including abstaining on an unknown order.
- Abstention: 3/3 unsupported questions abstain, 0 false abstains.

See `outputs/metrics.json` for the run's exact numbers.

## Honest limits

- Search is IDF-weighted word overlap, not vector search.
- Mock HyDE is a template plus a hand-written expansion table, not a
  language-model draft. It is labelled as such everywhere.
- Multilingual fixtures use placeholder tokens (for example `es_refund`)
  standing for foreign words, and English translation text with language
  tags, so the course stays pure English. No real cross-lingual embedding
  quality is measured.
- Routing, decomposition and follow-up rewriting are transparent keyword
  rules, not learned models.
- Tiny clean corpus: numbers are wiring checks, not quality claims.
