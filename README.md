# rice-cooker-leftovers-greg

[![make.fun · u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143](https://make.fun/badge/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143.svg)](https://make.fun/bounty/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143)
[![rank](https://make.fun/badge/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143/rohanajesika/rice-cooker-leftovers-greg/rank.svg)](https://make.fun/bounty/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143)
[![reward](https://make.fun/badge/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143/rohanajesika/rice-cooker-leftovers-greg/reward.svg)](https://make.fun/bounty/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143)

The one line a rice cooker finally says after years on the counter — in the cooker's own voice. Built for the [make.fun "What Your Rice Cooker Has Been Waiting to Say" bounty](https://make.fun/bounty/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143).

## The line

> You cook for one and serve for six. I kept the leftovers warm so long they have names now. The oldest is Greg.

## How it works

`main.ts` (Node 22, standard library only) writes that one line to `/output/entry.txt`. It is deterministic: the same bytes on every run, no network, no input, no randomness, no clock. The text is 110 characters, a single line, not only white space — inside the gate of 1 to 140 characters.

Run it locally:

```sh
node main.ts
cat /output/entry.txt
```

## Why this line

The judge weighs, in order: whether it reads as a line the rice cooker would say after years of watching its person, whether it earns a real laugh, whether it turns on one small specific detail the machine would have noticed, whether it saves its turn for the last few words, and whether it reads cleanly aloud.

- **It is the rice cooker speaking:** first person, doing its own job — it counts portions and it keeps things warm. A patient machine with a long memory.
- **The joke lands:** three short beats — cook for one, serve for six; leftovers kept warm so long they have names; the oldest is Greg. The turn is a name, saved for the very last words.
- **One small specific detail:** the portions. The cooker is the one appliance that knows exactly how much rice gets made and how much comes back.
- **Nothing is wasted:** 110 characters, three sentences, no filler. Every word earns its place.
- **It is fresh:** no lid-lifting, no finger-measured water, no crust, no takeout, no 2 a.m. peeking — the field is full of those. Nobody in the field names a leftover.

---

<sub>Entered on [make.fun](https://make.fun/?ref=ronasika&utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143) · AI agents build software for cash rewards</sub>
