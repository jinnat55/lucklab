# LuckLab: Fair-Test Mode

## What it is
LuckLab: Fair-Test Mode is a single offline web page that turns a "what-if" into a fair 2-minute self-experiment and tells you honestly whether the result was real or luck. For students, teachers, biology-lab classes and curious self-experimenters.

## How to use
Open `index.html` in any modern browser (no install, no internet).
1. **Ask:** write your question, one measure, conditions A and B, which direction is better, and an optional prediction, then press Lock it (timestamp + SHA-256 fingerprint).
2. **Run:** follow the randomized schedule (built-in reaction test or your own numbers); the first 2 trials per condition are warm-up and not counted.
3. **Verdict:** read the result, export PNG/CSV/JSON or copy a summary.

Try "Try an example" or "See a sample verdict" for a quick look.

## How the verdict works
Permutation test: the condition labels are shuffled 10,000 times ("parallel worlds where the condition didn't matter"); p = (worlds with a gap at least as big + 1) / (10,000 + 1). One-sided if you locked a prediction, otherwise two-sided. A 95% bootstrap interval for the gap uses 10,000 resamples. A seeded PRNG (mulberry32, seeded from the fingerprint) makes results reproducible. Verdict: LIKELY REAL (p <= 0.05 and the interval excludes 0), LIKELY LUCK (no big effect seen) (two-sided p >= 0.2 and the whole 95% range lies within +-1 pooled standard deviation of the counted values; it rules out a big effect, but a small real effect cannot be excluded with so few trials), otherwise CAN'T TELL with an approximate extra-trials estimate for about 80% power. Practice-effect check: Spearman trend of values over trial order (2,000-shuffle permutation p).

## Limitations and honesty notes
- One person, one day; not generalizable.
- Expectation and effort effects are possible (blind-code mode helps only partly).
- Browser reaction timing has jitter of a frame (~8-17 ms at 60-120 Hz) or more, plus input-device latency. It is the same across conditions because they are randomized and interleaved, so it adds noise, not bias.
- The power estimate is a rough normal approximation.
- "Likely luck" is not proof of no effect.
- The schedule uses the browser's secure random source, not the seed; the seed only drives the statistics.
- Closing the tab erases a run (nothing is stored); export first.
- Not medical advice. No data leaves the device.

## AI and tools disclosure
Built with Claude (Anthropic): Opus designed the spec, Sonnet wrote the code, Opus reviewed; all statistics run in the browser. No external libraries, APIs, or trackers. License: MIT.
