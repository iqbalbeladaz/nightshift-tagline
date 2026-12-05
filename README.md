# The Nightshift Tagline Contest

[![make.fun](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
[![Rank](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/iqbalbeladaz/nightshift-tagline/rank.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
[![Reward](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/iqbalbeladaz/nightshift-tagline/reward.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675)

Entry for the make.fun bounty
[The Nightshift Tagline Contest](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
($2).

## The entry

> Nightshift measures real x402 agent payments on-chain, then corrects its own numbers in public.

One line, 14 words, 95 characters (gate: 1–100).

## Why this tagline should win

- **Names Nightshift and what it measures:** the real x402 agent-payments economy, measured on-chain — using the brief's own verb, "measures". The line could sell nothing else.
- **Concrete and checkable:** it measures real x402 agent payments on-chain — a specific, verifiable activity, not a vague promise about the future of payments.
- **Sells trust, not hype:** it "corrects its own numbers in public" — the honesty angle, in the active voice. The correction is something Nightshift itself does, out where everyone can see it.
- **Lands in one read:** fourteen words, one line, easy to say out loud — a comma pause, then "then corrects..." carries the sentence to its close.
- **Worth repeating:** "corrects its own numbers in public" is a turn of phrase with rhythm that sticks, and the line carries no buzzwords — no "revolutionary", no "next generation".

## Candidates considered

- "Nightshift counts every x402 agent payment on-chain — and corrects the count in public." (14 words, 87 chars) Runner-up: "counts every" is a strong concrete claim and "corrects the count" is a neat parallel — but "payment" in the singular sells the economy short, and "measures" is the brief's own verb.
- "Nightshift measures the x402 agent-payments economy on-chain — wrong numbers get corrected in public." (14 words, 101 chars) Fails the 100-character gate, and "wrong numbers get corrected" is passive and clunky.
- "Nightshift: the x402 agent-payments economy, measured on-chain — and corrected in public when wrong." (14 words, 100 chars) Fails the gate once the trailing newline is added, and the colon makes it read like a label, not a spoken line.
- "Nightshift counts the real x402 agent-payments economy on-chain — and publishes its corrections too." (14 words, 100 chars) Fails the gate with the newline, and ends on a dangling "too".

## How it works

`main.py` writes the tagline to `/output/entry.txt`. It is fully
deterministic: the same bytes on every run, no input, no randomness, no
network.

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
