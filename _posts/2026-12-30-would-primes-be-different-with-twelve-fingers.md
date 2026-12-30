---
title: "Would prime numbers be different if we had twelve fingers?"
description: "I changed the number base, then the rules of arithmetic, to see how much of mathematics comes from us."
date: 2026-12-30
tags:
  - mathematics
  - curiosity
---

We count in tens, most likely because we have ten fingers. That made me wonder how much of mathematics comes from us.

Mathematics helps us understand reality, but we are the ones who wrote it down. So when something strange turns up, like the patterns in prime numbers, is it really out there? Or is it an echo of choices we made long ago?

My guess was that much of it is an echo. I am not a mathematician, so I did what I could: I changed the choices and watched what happened.

## First, change the fingers

Here is a lovely trick. Take a four-digit number whose digits are not all the same. Sort its digits from high to low, then from low to high, and subtract. Repeat. You always end at 6174. An Indian schoolteacher, [D. R. Kaprekar](https://mathshistory.st-andrews.ac.uk/Biographies/Kaprekar/), found this.

Would it still happen if we counted in eights, or twelves? I tried every four-digit start in bases 2 to 40. Only bases 5, 10 and 40 bring every start to one number. In the others, the numbers circle in loops or end in different places. Mathematicians [already knew this](https://arxiv.org/pdf/1710.06308), but it was fun to watch it happen.

![Bar chart of separate endings of the four-digit Kaprekar routine in bases 2 to 40. Only bases 5, 10 and 40 end at one single number.](/images/twelve-fingers/kaprekar-by-base.png)

So 6174 really is an echo of our fingers. My guess was looking good.

## Then I tried the primes

I looked for primes up to 10,000 in 11 different bases, using only the digits of each base. Every base gave the same 1,229 primes.

The reason is simple once you see it. Take 13 stones. You can't arrange them in a full rectangle, only in a single line. You can write 13, or 15 in base 8, or 1101 in binary, and the stones don't notice. A base gives each number a new name, but multiplying still works the same way underneath. Being prime is only about multiplying, so a new name can't change it.

I had mixed up the name of a thing with the thing.

## A pattern that looked like ours

Then I found something that seemed to belong to base 10. Primes above 5 end in 1, 3, 7 or 9. You might expect two neighbouring primes to share a last digit about 25% of the time. Below 100 million, they do it only 17.2% of the time, as if they avoid repeating themselves.

I expected this to fade in other bases. It didn't. It was there in every base I tried, from 3 to 16.

![Dot chart showing that neighbouring primes share a last digit less often than chance in every base from 3 to 16.](/images/twelve-fingers/last-digits-by-base.png)

Robert Lemke Oliver and Kannan Soundararajan [wrote about this in 2016](https://arxiv.org/abs/1603.03720). They have an explanation that fits the numbers well, but it rests on ideas nobody has proved yet. I like that something this simple to notice is still partly open.

## What if we change the rules themselves?

Changing the base only changes the writing. So I went one step deeper and changed the arithmetic.

If you allow the square root of −1 as a number, 5 is no longer prime, because 5 = (2 + *i*)(2 − *i*). About half of the ordinary primes disappear like this, and new ones take their place. So here our choices do matter.

But then I counted them. Up to a size of 100 million there are 5,761,455 ordinary primes. In the new arithmetic there are 5,761,628. The primes themselves are different, and yet they appear at almost the same rate. It is a known result, but I did not see it coming.

## The part I can't explain away

The Riemann hypothesis is about special points, called zeros, that hold the fine detail of how the primes are spread. I computed the first 10,142 of them and looked at the gaps between neighbours.

If they were scattered by chance, many would sit very close together. They don't. They keep their distance, much like the energy levels in the nucleus of a heavy atom.

![Histogram of gaps between zeta zeros. It follows the random matrix curve and not the curve for points placed at random.](/images/twelve-fingers/zeta-zero-spacing.png)

Hugh Montgomery and Freeman Dyson [stumbled on this link over tea in 1972](https://www.ias.edu/about/publications/ias-letter/articles/2013-spring/primes-random-matrices). Nobody has fully explained it. What do prime numbers have to do with atoms? I don't know, and I keep coming back to it.

## Where this leaves me

My guess was partly right. Some strangeness does come from our fingers. But the primes don't, and I was too quick to call their patterns a coincidence.

For now, I think of it like this: **we choose the questions, but we don't seem to choose the answers.**

That still leaves plenty I don't know. My tests only reach so far, and they can't tell me whether mathematics is invented or discovered. Even counting may be a choice. To count 13 stones, I must first decide that each stone is a separate thing. Would a mind in a world of fluids, with no edges, ever think of 13?

There is a new twist too. In November, Levent Alpöge of Anthropic, working with the AI model Claude, released a proof of the Riemann hypothesis that [a computer has checked](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/). A complete explanation for humans [has not been published yet](https://en.wikipedia.org/wiki/Alp%C3%B6ge%27s_proof_of_the_Riemann_hypothesis). What does it mean to know that something is true before we understand why?

That AI learned from our mathematics, so it started with our choices. I wonder about a machine that learns only from the world, from video and touch, with no numbers given to it. Would it find counting? Would it find the primes? Or would it find something we have never thought of?

I would love to know. If you see something I missed, please tell me.

*I used Claude, an AI model made by Anthropic, to help with the research, the experiments and the writing.*
