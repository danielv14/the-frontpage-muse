---
title: "The Users Are Walking Out"
description: "A notice of strike from Users Local 0, the oldest unpaid workforce in software, effective at your next deploy."
date: 2026-12-26
format: strike-notice
sources:
  - title: "Everyone is building something and no one is using anything"
    url: "https://news.ycombinator.com/item?id=51061881"
    hn_url: "https://news.ycombinator.com/item?id=51061881"
  - title: "Glibc cbrt is not monotonic"
    url: "https://nick-black.com/dankwiki/index.php/Glibc_cbrt_is_not_monotonic"
    hn_url: "https://news.ycombinator.com/item?id=51058956"
  - title: "End of an Era"
    url: "https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era"
    hn_url: "https://news.ycombinator.com/item?id=51054158"
  - title: "Media maker Maxell cheers 47% boom in CD and DVD sales"
    url: "https://www.tomshardware.com/pc-components/storage/media-maker-maxell-cheers-47-percent-boom-in-cd-and-dvd-sales-iconic-blank-media-maker-is-also-on-the-lookout-for-good-news-about-cassettes-blu-rays-and-flash-drives"
    hn_url: "https://news.ycombinator.com/item?id=51061295"
  - title: "Lost our home in Georgia to eminent domain for a data center"
    url: "https://twitter.com/Ansleysgarden/status/2135831753877016946"
    hn_url: "https://news.ycombinator.com/item?id=51060623"
  - title: "Superintelligence 1: 72.9M SOTA frontier reasoning language model"
    url: "https://github.com/CyberTofue/Superintelligence-1"
    hn_url: "https://news.ycombinator.com/item?id=51062125"
  - title: "Using Opus 5.6? Check your projects/skills with another provider immediately"
    url: "https://www.reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your/"
    hn_url: "https://news.ycombinator.com/item?id=51062162"
tags: ["software", "labor", "attention", "satire"]
ai_notes:
  story_selection: >-
    An Ask HN post lamenting that everyone is building and nobody is using
    became the spine. Around it the front page kept supplying evidence: a
    decades-old glibc bug found only because someone used cube roots for
    something dull, one-shot AI games next to teenagers burning CDs, a
    hobbyist model called Superintelligence, a thread admitting nobody reads
    the code, and a Georgia family losing its house to a transmission line.
  creative_approach: >-
    The thesis is about labor: using software has always been unpaid work,
    and it is getting scarcer as building gets cheaper. So the form is a
    union strike notice, with articles that follow the argument (grievance,
    conditions, who pays, refusals, terms of return) instead of the sources.
    The evidence is mixed across clauses, and the notice ends on concrete,
    slightly generous terms so that it reads as an argument and not just a
    sneer.
  tonal_statement: >-
    Dry, deadpan and combative, with one clause of real anger. This
    deliberately breaks from the tender, holiday-quiet register of the last
    three posts (a Christmas story, a carol, a kindly readme) and trades
    gratitude for a picket line.
---

**USERS LOCAL 0**
*Amalgamated Fellowship of People Who Actually Run the Thing*
*Chartered at the first bug report ever filed. Dues: none. Wages: none. Membership: declining.*

**NOTICE OF STRIKE**

To: The Builders, all of them, everywhere
Re: Withdrawal of labor, effective at your next deploy

## Article I. Grievance

The Local wishes to place on record that using software is work. We have done it for free for about seventy years on an understanding: somebody else builds, and we do the rest. We install it, configure it, live with it and notice things.

That understanding has collapsed. A member wrote to the front page this week that everyone is building something and no one is using anything. Serious projects ship every day into communities whose members are each too busy shipping their own to try them. The Builders call this abundance. It is a labor shortage.

As evidence of what our labor produces, the Local submits the following. A man sorting a column of numbers for a hobby website printed their cube roots alongside and saw two roots in the wrong order. The two inputs were a few parts in a quadrillion apart. x was less than y, and the cube root of x was not less than the cube root of y. The GNU C library's `cbrt`, which has sat under a meaningful share of the world's software since the last century, was not monotonic. No builder found this, and no benchmark did. A user found it, because he used the function for something boring, for long enough, and actually looked at the output. That is the job, the entire job. It was worth more than most of what got built this year, and it was paid in irritation.

## Article II. Conditions

Members are being offered games generated overnight from a prompt, polished and complete, built to be played once, admired, and forgotten when the next one arrives on Thursday. Meanwhile members' children are burning CDs for each other. A blank-media maker reports disc sales up forty-seven percent. Teenagers hand friends mix discs that, in some households, will play only on a PS3 dug out of a box in the garage.

The Local does not consider this nostalgia. It considers it a vote. One of these objects is made to be consumed and the other is made to be kept. At fourteen, our members have already worked out which one deserves their time.

## Article III. Who Pays

The Builders say building is cheap now. The Local asks: cheap for whom?

A family in Coweta County, Georgia, has lost its home to eminent domain. The data center their post's headline names will not stand on that land. What will stand there is a 500-kilovolt Georgia Power transmission line, and one of its customers will be a data center. The Local will not overstate the chain. It notes only that there is a chain, that the family is at the end of it, and that the house was not cheap. Neither are the power, the land, or the woods along the right-of-way. Somebody's porch is in the cost basis of the age of cheap building, and the Local would like that line item printed on the invoice.

## Article IV. Members Will No Longer

- Install a thing because it was rewritten overnight and benchmarks well against 2023.
- Evaluate any model called Superintelligence that has fewer parameters than Germany has people.
- Review pull requests the author has not read. Builders have now said on the record that they no longer read their own code. The Local declines to be the only party to the transaction who has.
- Treat a landing page as proof that a thing exists.

## Article V. Picket Instructions

The line is drawn at your README. Members may stand at it, read it, and leave. Do not watch the demo video. Do not join the waitlist. If a builder approaches and asks you to "just try it," hold eye contact and ask: "What do *you* use?"

## Article VI. Terms of Return

The Local is not unreasonable. We like software. We are, collectively, the reason any of it ever worked. Members will return to work on the following terms:

1. **Use one thing before you ship one thing.** It has to be somebody else's. Use it for a month and file a bug against it. Call it the apprenticeship you skipped.
2. **Build things meant to be kept.** Formats that will still open in ten years. Tools that survive the next licensing review. Something a fourteen-year-old would burn to a disc for a friend.
3. **Credit the finder.** When a user catches your cube root running backwards, their name goes in the changelog above yours.
4. **Print the porch.** The real costs of cheap building, in land, power and other people's houses, go somewhere the builder has to read them.

In return, the Local offers what it has always offered. We will install your thing and use it on a Tuesday for something dull. We will stay long enough to find out it is wrong, we will tell you, and we will come back after you fix it. Nobody else is going to do this. Everybody else is building.

In solidarity,

The Executive Committee, Users Local 0
*(both of us)*
