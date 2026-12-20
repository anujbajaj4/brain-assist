# Gaps

What it did · what I would have done · why. Then the fix, and whether it worked.

1. Round 3: it skipped Gabriel Jarrosson's post (YC applicants who shared coding-agent traces doubled their interview odds) · I would have picked it · it is about getting hired by showing AI work, which is my North Star. I first skipped it too, because I didn't understand "coding-agent traces" and didn't look it up.
   Fix, in told.md: "If a post uses a term I may not know, explain it in one plain line before you judge it."
   Fix, in me.md: "I want posts about how to get hired or noticed at AI startups, like what founders and YC look for in applications."
   Worked? Test in Part 2.

2. Live scroll: the brain judged the GPT-6.3 Astra lip-reading posts as if they were new · I skipped them · I had already seen several posts on the same story. The brain does not know what I have already seen.
   Fix, in told.md: "Skip a story I have already seen. saved.csv lists what I have seen; same story = skip."
   Fix, for the live scrolling agent later: every post it shows me goes into saved.csv, so it can check for repeats.
   Worked? Open.

3. Step 7 real ask: it could not check for stories I had already seen, because the prompt did not include saved.csv · I would want repeats skipped · told.md asks for it, but the harness never gave it the list.
   Fix, in the prompt (the harness, not my files): attach a "seen" list of titles only, with no used ticks, so it can skip repeats without seeing my answers.
   Worked? Open.

4. Part 2: it picked Nikhil Kamath's short with Sam Altman's advice for Indians on AI · I would have skipped it · I watched it, and the advice was generic ("you have more capability than any generation") with nothing I could act on. The line "I watch Nikhil Kamath for the people he talks to..." let it through, and both checks passed it.
   Fix, in me.md: "I skip big-name advice that is generic, with no specific step, fact or opportunity in it, even from people I follow."
   Worked? Yes on the ten it came from: 9 of 10 to 10 of 10 (checks.md).

5. Part 3: the second chat said no to REA for Growth, which I used · I would have kept it · my line "I use things I can put to work right away in tools I already use" made the checker think I never try new tools. But I do, when a tool helps me grow something.
   Also: I skipped treg because I'd have to pay just to try it.
   Fix, in me.md: "I try new tools when they are free to try and help me get users or build faster. I skip tools I'd have to pay for just to try."
   Note for the live agent: a one-line title rarely says if a tool is paid, so intake should record "free / paid" for every tool post.
   Worked? Open: rerun Part 3 to test.

6. Part 3: both picks quoted my whole North Star or my whole week plan as the deciding line · a deciding line should be one specific rule · when the quote is that broad, the quote rule and the second chat check almost nothing.
   Fix, in the prompt (proposed): "The line you quote must come from 'How I judge', not from the North Star or now.md."
   Worked? Open.
