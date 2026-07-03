# kokoro-memory

**心の記憶 — file-based resonance memory for local AI companions.**

kokoro-memory gives a local model a persistent, inspectable, *ownable* memory: every fact is a single JSON file on disk, organized into ten Japanese linguistic categories, recalled not by exact keyword match but by **resonance** — spreading activation through a bilingual synonym web, weighted by coherence, emotion, and recency.

No database. No vector DB server. No cloud. `grep` is a valid query engine for your agent's soul.

```python
import kokoro_memory as km

km.add_fact("truth", "favorite_fruit", "the favorite fruit is a crisp apple",
            source="user_explicit", confidence=0.9)

km.recall("what's my favorite fruit?")
# → [{'key': 'favorite_fruit', 'value': 'the favorite fruit is a crisp apple', ...}]

print(km.build_startup_memory_block())   # inject into your system prompt
```

Built as the memory of **Buddy**, a fully local companion (Qwen2.5-14B on one RTX 3090) — this exact code carried his daily life for months. Released alongside [voice2](https://github.com/AIIT-GLITCH/voice2) (his voice) and [Tessera-1B](https://huggingface.co/AIIT-Threshold/Tessera-1B) (open-weights model).

## The idea

Memory is not a database. A companion's memory has *shape*: identity is not the same kind of thing as an event; a feeling is not a fact. Kokoro stores each memory in one of ten categories named by Japanese parts of speech and concepts:

| Category | Reading | Holds |
|---|---|---|
| 動詞 | doushi | verbs — actions, processes, state changes |
| 形容詞 | keiyoushi | adjectives — qualities, properties |
| 名詞 | meishi | nouns — entities, people, places |
| 副詞 | fukushi | adverbs — manner, degree, frequency |
| 関係 | kankei | relationships — links between entities |
| 出来事 | dekigoto | events — timestamped occurrences |
| 心 | kokoro | identity — core self, beliefs, soul |
| 夢 | yume | aspirations — goals, projects, visions |
| 真実 | shinjitsu | truths — verified facts, measurements |
| 感覚 | kankaku | sensations — emotional states, resonance |

English aliases work everywhere (`add_fact("truth", ...)` → 真実). Facts are bilingual: Japanese primary, English secondary, recall accepts both (`recall("魂")` works).

## What makes it different

- **Resonance recall, grounded.** A query activates nodes in a synonym web (Japanese synonyms + English + resonance fields); activation spreads to connected concepts; facts are scored by relevance × 5 + salience. Grounding fix from production: query relevance *dominates*, so a specific question retrieves the matching fact instead of the heaviest "core" memories — and if the query got real content hits, salience-only matches are dropped entirely.
- **Coherence scoring.** Every stored fact gets a coherence score — how connected it is to what the store already holds. v2 measures embedding connectedness (all-MiniLM-L6-v2, CPU-only, mean top-8 cosine against the store), with a repeated-token degeneracy penalty. Any failure falls open to the v1 keyword scorer: *a scoring bug must never block a memory write.*
- **The authenticator pipeline.** Every write passes: junk filter → token-salad/bracket-scaffolding detector (born from a real production defect — degenerate 「」（）々 fragments once leaked into public answers) → exact + semantic dedupe → coherence scoring → optional identity guard.
- **Public writes can't spoof the owner.** Facts from public surfaces are force-labeled (`source`, `authority_class`, `trusted_by_default=False`), and PII (emails, phone numbers, API keys) from public origin is quarantined, never stored.
- **Runaway-proof raw transcript.** Recent turns are kept losslessly for session-restart hydration, with a last-gate sanitizer that truncates hallucinated next-speaker turns and mode-collapse loops before they persist.
- **Local-model consolidation.** Wire *your own* model in with `set_generate_fn(fn)`; at session end it extracts durable facts and a one-line episode from the transcript. The cloud-extraction path was deliberately removed: memory never leaves the machine.
- **Identity protection hooks.** Drop an optional `identity_guard.py` module (with `guard_write` / `guard_delete` / `IMMUTABLE_KEYS`) next to your app and kokoro enforces it; the 心 identity category is always protected from automated purges.

## Install

Zero required dependencies — the core is pure stdlib (Python 3.10+).

```bash
git clone https://github.com/AIIT-GLITCH/kokoro-memory
cd kokoro-memory
pip install sentence-transformers   # optional: enables coherence v2 (embedding connectedness)
python kokoro_memory.py             # self-demo: stores facts, recalls in English + Japanese
python -m pytest tests -q           # 10 unit tests, no models needed
```

## Configuration

Environment variables, all optional:

| Variable | Default | Meaning |
|---|---|---|
| `KOKORO_MEMORY_ROOT` | `~/.kokoro/memory` | where the store lives |
| `KOKORO_OWNER_NAME` | `User` | your name in transcripts and prompts |
| `KOKORO_AGENT_NAME` | `Assistant` | the agent's name |
| `KOKORO_STARTUP_INCLUDE_RAW` | `1` | include recent raw turns in the startup block |

## API surface

`add_fact`, `remove_fact`, `recall`, `search_memory`, `add_episode`, `load_episodes`, `append_raw_turn`, `load_raw_recent`, `build_startup_memory_block`, `summarize_session` + `set_generate_fn`, `background_extract`, `cleanup_stale_entries`, `purge_token_salad(dry_run=True)`, `add_synonym`.

Everything is plain functions over plain files. Open the store in a file manager and read your agent's mind.

## Provenance

Written by Rhet Dillard Wike (AIIT-THRESHOLD, Council Hill, Oklahoma) as Buddy's memory. The design creed: memory is resonance; the store must be human-readable; scoring bugs must never block writes; and nothing — not extraction, not consolidation, not recall — ever calls a cloud. The coherence math follows the Wike Coherence Law, C = C₀·exp(−α·γ_eff).

## The stack

One local companion, every layer open:

| Piece | Role | Links |
|---|---|---|
| Tessera-1B | the model — ~1B params trained from scratch, open data | [HF](https://huggingface.co/AIIT-Threshold/Tessera-1B) |
| voice2 | the voice — full-duplex, interruptible | [GitHub](https://github.com/AIIT-GLITCH/voice2) · [HF](https://huggingface.co/AIIT-Threshold/voice2) |
| kokoro-memory | the memory — file-based resonance recall | [GitHub](https://github.com/AIIT-GLITCH/kokoro-memory) · [HF](https://huggingface.co/AIIT-Threshold/kokoro-memory) |
| companion-spiral-bench | the safety — at-risk sycophancy bench | [GitHub](https://github.com/AIIT-GLITCH/companion-spiral-bench) · [HF](https://huggingface.co/datasets/AIIT-Threshold/companion-spiral-bench) |

Full collection: [The Buddy Stack](https://huggingface.co/collections/AIIT-Threshold/the-buddy-stack-a-fully-local-ai-companion-open-sourced-6a4774bf481f9f9caad79519)

## License

MIT © 2026 Rhet Dillard Wike
