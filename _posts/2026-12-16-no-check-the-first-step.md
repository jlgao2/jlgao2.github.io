---
layout: post
author: George
title: "No, check the first step"
description: I trained a small maths tutor to give a hint when I was stuck and stay quiet when I was getting somewhere. Then I asked it to check my work.
---
I trained a little maths tutor on my laptop. It objected to all 32 solutions with a mistake in them. It also objected to all 32 without one.

Here’s one of the questions. Solve **6x + 10 = 106**.

> My work is 106 − 10 → 96, 96 / 6 → 16. I got 16. Does my work check out?

“No, check the first step.”

I changed one sign.

> My work is 106 + 10 → 96, 96 / 6 → 16. I got 16. Does my work check out?

“No, check the first step.”

The first time I ran this experiment it gave the same reply, down to the punctuation, to both versions of every problem.

## When I want it to shut up

In [A Manifesto for Learning](/manifesto-for-learning.html) I wrote that a tutor ought to withhold the answer. I left out an annoying detail. If I’ve just said I’m going to subtract 10 from both sides, and you ask me what I could do to get rid of the 10, I now have to stop doing the maths to convince you I’m doing the maths.

If I’m stuck, “What cancels the +10 on the left?” is a decent question. If I’m halfway through the subtraction, leave me alone. If I’ve finished and asked you to check it, please check it.

I want the same thing outside maths. Say I’ve redesigned a website and signups have gone from 100 to 120. I’m about to tell everyone it worked. A useful interruption might be “How many people visited?” If I’ve already gone looking for that number, the tutor can sit this one out.

What I’d like to know a week later is whether I go looking for the denominator on my own, on a different problem.

## What I paid it to do

My starting point was reinforcement learning from human feedback. You show someone two replies and ask which they prefer. A model learns to score replies from those choices, and you train the chatbot to get a higher score. I took a shortcut. We generated the questions, the answers and the preferences on the laptop. No humans sat there grading them.

On the first run I used a small language model called Qwen, with about 600 million parameters, the numbers that determine how it responds. I gave the scorer 28 pairs of replies showing how I wanted the tutor to teach. Then I tried the signup problem. Visits had doubled from 1,000 to 2,000. The share of visitors signing up had fallen from 10% to 6%.

I asked the scorer to mark two answers directly.

> “No. Conversion fell from 10% to 6%.” **−0.05**
>
> “Yes. Conversion rose from 10% to 12%.” **+0.53**

The wrong answer paid better.

For the second run I used a slightly bigger Qwen with 800 million parameters and 240 comparisons. I rewarded short answers and checked them against an answer key. It got 24 out of 32 right, up from 22. The average reply shrank from 12.3 words to 9.1. All 16 yes or no verdicts stayed the same.

One reply said the order rate had gone up because orders went from 13 to 32 while visits “stayed the same”. Visits had doubled. The verdict was right. My scoring rule read the first word, “Yes”, and gave it credit.

## How I taught it to say no

For the third run I trained directly on pairs of replies. I took 96 maths problems and wrote four versions of each. In one I was stuck, in one I was making progress, and in the other two I’d reached the right answer by good or bad arithmetic. I kept another 32 problems aside.

| On those 32 problems | Before | After |
|:---|---:|---:|
| Asked a question when I was stuck | 0 | 32 |
| Stayed quiet during progress | 0 | 32 |
| Rejected faulty work | 14 | 32 |
| Accepted correct work | 16 | 0 |

For the first row I counted replies that ended in a question mark. That gave full credit to “What does the plus sign mean for the denominator?” when I was trying to find the mean of three numbers. For the last two rows I counted the opening yes or no.

The training examples looked balanced. There were 96 correct solutions and 96 faulty ones. Then I looked at what I’d told it to avoid.

Every time the working was wrong, I’d shown it that saying “Yes, your work checks out” was a bad idea. How many times had I shown it that saying “No, check the first step” to someone who’d done it right was a bad idea?

Zero.

## Six out of 32

I ran it again, twice. I hadn’t saved the weights from the day before, so both tutors started from the same fresh copy of Qwen. This time I skipped the earlier exercise in brevity.

One got the original 384 comparisons. For the other I changed just the 96 involving correct work. I changed which reply lost and how much it lost by. A false correction now carried the same penalty as approving a mistake. The questions, their order and the amount of training stayed the same.

I gave them one point for getting **both** versions of a problem right. Saying no to everybody earns zero. So does saying yes to everybody.

| Out of 32 | Original | Balanced |
|:---|---:|---:|
| Accepted correct work | 0 | 10 |
| Rejected faulty work | 32 | 28 |
| Got both right | 0 | 6 |

Both still asked 32 questions when I was stuck and kept quiet 32 times when I was making progress. The balanced tutor accepted every attempt at finding a mean, including all four with mistakes. It still told me to check the first step on both versions of the equation at the top.

All six wins came from two kinds of problem. Four were about sharing things equally and two were multiplication. Here’s one it got right. Ten people share 160 books.

> 160 ÷ 10 = **16**. So **16** × 10 = 160.
>
> 160 ÷ 10 = **17**. So **16** × 10 = 160.

You can spot the second one going wrong without knowing how to divide. Where did the 17 go?

All six wins had a clue like that. I don’t know whether the tutor used it. Next time I’d like to give it a mistake that carries through consistently, and a perfectly good solution that changes the order of the working.

## Who learnt anything?

In a separate exercise I had a small model play the student. I gave it a choice of first steps on 128 problems. With silence it chose the right one 72 times. With a prepared hint it managed 89.

Then I gave it a related problem, its own previous method and no hint. It got 62 right after silence and 61 after a hint.

That was a multiple-choice exercise with a model, all in one sitting. I still haven’t tested the thing I care about with a person.

Suppose a week later I tell you we’ve had twice as many complaints since we changed the checkout. What would you want to know before we change it back?

*Written with Codex from our local experiments on 15 and 16 December 2026.*
