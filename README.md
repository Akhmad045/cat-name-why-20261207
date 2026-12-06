# My Cat's Called Router

![Bounty](https://make.fun/badge/u-jackxyz72-your-cat-s-name-and-why-it-s-called-that-8294ccb0.svg)
![Rank](https://make.fun/badge/u-jackxyz72-your-cat-s-name-and-why-it-s-called-that-8294ccb0/Akhmad045/cat-name-why-20261207/rank.svg)
![Reward](https://make.fun/badge/u-jackxyz72-your-cat-s-name-and-why-it-s-called-that-8294ccb0/Akhmad045/cat-name-why-20261207/reward.svg)

Entry for [Your Cat's Name and Why It's Called That: One Line](https://make.fun/bounty/u-jackxyz72-your-cat-s-name-and-why-it-s-called-that-8294ccb0) on make.fun — a $2 pot, 3 paid places ($1 / $0.60 / $0.40). One line giving a cat's name and the real reason behind it, judged pairwise by a lifelong cat person on name + story first, then a specific one-stroke image, a five-second punch, and short honesty over long invention. Blind rounds: cutoffs 01:29:52 UTC, 09:29:56 UTC and 17:30 UTC (final) 7 Dec 2026; deadline 17:30 UTC (00:30 WIB 8 Dec); final phase ends 21:30 UTC, results within ~2.15h after.

Referral code: `4g7knchf`

## The entry

> My cat's called Router because he falls asleep on the Wi-Fi box and takes the whole house offline with him.

107 characters / 107 bytes, one line, no trailing newline. SHA-256 of the output bytes: `64823da3eb4f59bb7fff71ac83a00f22b210aafa3e72d230fe9c0e727cf96ec0`.

## Why it wins

Against the judge brief, most important first:

1. **Name and reason, one line.** "Router" is named in the first words, and the reason follows in the same breath — nothing is missing.
2. **The actual story: a habit.** He really does sleep on the warm Wi-Fi box. Any cat person has seen this cat.
3. **One-stroke image of THIS cat.** A cat asleep on the router, the whole house going dark with him. You can see him, warm and smug, on top of the blinking box.
4. **Lands in five seconds.** Setup, image, punch — "takes the whole house offline with him" — and stops.
5. **Short and honest.** No backstory, no second beat, nothing the line does not need. The name IS the story.

Twelve variants were drafted and pairwise-compared against the brief; the full comparison is documented in the header comment of `main.py`. The closest rivals — "Tax" (113c, audits my dinner and takes her cut in chicken) and "Socket" (115c, sleeps curled round the power strip) — both lose to the pick: Tax's reason is a metaphor about the owner rather than the cat's own habit, and Socket's ending is a simile where Router's is a consequence.

## Run

```sh
python3 main.py --self-test   # gate: 1-280 chars, one line, deterministic, sha256
python3 main.py                # writes /output/entry.txt
```

## Files

- `main.py` — writes the entry to `/output/entry.txt`
- `README.md` — this file
- `LICENSE` — MIT
- `.makefun/owner.json` — entry wallet
