# Part 2: the check and the gap, tested

Ten saves no round had used: items 11 to 20 of my early-November list. I know which ones I used, so I can score any change. Every chat was new, with no memory and no other context.

1. The LLM picks, and quotes the line from my files that decided each pick.
2. A rule: is that line really in my files, word for word? (checked by exact text match)
3. A second chat: does that line support this pick? Yes or no.
4. I look at what failed, and at what it never picked.

## Before the fix: 9 of 10

| # | What I saved | Did I use it? | It picked | Points |
|---|---|---|---|---|
| 1 | Short (Nikhil Kamath): Zerodha Hit The 15% Cap · WTF Is Payments? |  |  |  |
| 2 | Short (Nikhil Kamath): Sam Altman's Advice On How Indians Should Leverage AI |  | yes | -1 |
| 3 | Video (Mark Manson): Once You Understand This, Talking to People Becomes Effortless | Near |  |  |
| 4 | Video (Markets by Zerodha): Did 50 crore Indians really escape poverty? · IndiGo Q2 results · The Daily Brief |  |  |  |
| 5 | Short (Nikhil Kamath): The Mindset That Builds Rich Nations |  |  |  |
| 6 | Short (Varun Mayya): Anthropic just released Claude Fable 5.2 | Used | yes | +10 |
| 7 | Short (Nikhil Kamath): Why China Grew Faster Than India |  |  |  |
| 8 | Video (The Life Guide): Sun Tzu - The Art of War Explained In 5 Minutes |  |  |  |
| 9 | Laws of UX: Aesthetic-Usability Effect |  |  |  |
| 10 | Laws of UX: Jakob's Law |  |  |  |

Its reply:

```
6 | "I want news about new AI models and changes to the ones I use (Claude first, then Gemini, GPT and others), especially launches with benchmarks that compare them, because it decides what I pay for and use." | Claude model news
2 | "I watch Nikhil Kamath for the people he talks to and the opportunities they point to, and for how he thinks in questions." | Nikhil Kamath opportunities
```

## What the checks did

| It picked | Test | Did I use it? | Line in my files? | Second chat | Why |
|---|---|---|---|---|---|
| Varun Mayya: Anthropic just released Claude Fable 5.2 | before the fix | Used | yes | yes | It's news of a new Claude model, and your files put Claude first. |
| Nikhil Kamath: Sam Altman's advice on how Indians should leverage AI | before the fix | No | yes | yes | A Nikhil Kamath short with Sam Altman, the kind of guest the line says you watch him for. |
| Varun Mayya: Anthropic just released Claude Fable 5.2 | after the fix | Used | yes | yes | A new Claude model is exactly the "Claude first" model news that line asks for. |

Both checks passed the wrong pick. The line itself was too broad, so a check that the line is real and supports the pick cannot catch it. The fix has to go in the line.

## The gap, fed back

I watched the Sam Altman short and found it generic ("you have more capability than any generation"). One line added to me.md:

```
- I skip big-name advice that is generic, with no specific step, fact or opportunity in it, even from people I follow.
```

Rerun on the same ten, new chat:

```
6 | "I want news about new AI models and changes to the ones I use (Claude first, then Gemini, GPT and others), especially launches with benchmarks that compare them, because it decides what I pay for and use." | new Claude model
```

| | Files before the fix | With the fix |
|---|---|---|
| The 10 unseen saves (items 11 to 20) | 9 of 10 | 10 of 10 |

The fix removed the one wrong pick and kept the right one. One run each, on ten items, so a small change like this could partly be noise.

## Testing the fix on items it was not built from

The fix came from the November saves (items 11 to 20). To check it is not just tuned to those, I ran the 24 Round 4 items (YouTube subscriptions + LinkedIn, scrolled 20 Dec) twice in new blank chats: once with me.md from before the fix, once with me.md after it. Only me.md changed.

| | me.md before the fix | me.md after the fix |
|---|---|---|
| Picks | 14 (the "MIT + NO CLAUDE" licence post), 24 (o11, YC W26, hiring) | 24 |
| Score | 9 of 10 | 10 of 10 |

Same result as on the November items: the fix kept the right pick and dropped the wrong one. Note: the "after" me.md also had the free-to-try line from Part 3. One run each, and my tick on item 24 is a prediction until 27 Dec 2026.
