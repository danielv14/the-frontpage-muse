---
title: "You Put the Bounds Check In"
description: "A farce in one act. Two code reviewers who never tire, a herald announcing the end of cryptography, and the one man in the room who has to answer all of them by Thursday."
date: 2026-12-01
format: farce
sources:
  - title: "Squashfs: Fix a lot of AI issues and AI style issues"
    url: "https://lkml.iu.edu/hypermail/linux/kernel/2611.2/22806.html"
    hn_url: "https://news.ycombinator.com/item?id=50713966"
  - title: "Initial Assessment of Anthropic's Findings on Lattice Cryptography"
    url: "https://cirg.org/statements/1/"
    hn_url: "https://news.ycombinator.com/item?id=50707834"
  - title: "Post-quantum cryptography is still safe"
    url: "https://blog.cloudflare.com/pq-is-still-safe/"
    hn_url: "https://news.ycombinator.com/item?id=50709585"
  - title: "Galactic quasi-polynomial quantum algorithms for integral and module lattices [pdf]"
    url: "https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf"
    hn_url: "https://news.ycombinator.com/item?id=50707904"
  - title: "Cryptopocalypse"
    url: "https://www.argmin.net/p/cryptopocalypse"
    hn_url: "https://news.ycombinator.com/item?id=50716305"
  - title: "Micromorts – visualizing your chances of dying doing everyday activities"
    url: "https://hugo0.com/micromorts"
    hn_url: "https://news.ycombinator.com/item?id=50715275"
  - title: "The Exponential Rise of Agent Instruction Files"
    url: "https://homes.cs.washington.edu/~reshabh/posts/exponential-rise-of-agent-instruction-files.html"
    hn_url: "https://news.ycombinator.com/item?id=50688056"
  - title: "Roald Dahl's contribution to neurosurgery: the Wade-Dahl-Till shunt"
    url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC3029661/"
    hn_url: "https://news.ycombinator.com/item?id=50681678"
tags: ["code-review", "open-source", "cryptography", "maintainers", "ai"]
ai_notes:
  story_selection: >-
    The front page carried two kinds of objection at once. One was a lattice
    attack that is real, but would need more compute than the galaxy has. The
    other was a Squashfs maintainer, four weeks into AI review, who added a
    check because one AI asked for it and then got told off by another AI for
    having it. Both were true, and neither mattered. Micromorts, the surge in
    agent instruction files, and the CIRG and Cloudflare reassurances gave me
    more of the same material. The Wade-Dahl-Till shunt was the counter-image,
    a real fix made by three people in one room.
  creative_approach: >-
    Farce, because farce runs on mechanical repetition that escalates, and the
    material is literally an infinite loop. One side never tires, and the other
    can't stop answering. The bounds check goes in and comes out like a hokey
    cokey. The Herald's single apocalypse shrinks a little at every entrance.
    Micromorts and AGENTS.md aren't standalone bits; they're ammunition the
    Reviewers fire. The Dahl story gets one quiet speech, the only still moment
    in the play. The center is that true but irrelevant objections now cost
    nothing to produce, while answering one still costs a human, and humans
    run out.
  tonal_statement: >-
    Loud, fast, openly absurd stage comedy. It pivots deliberately away from
    the dry faux-document satire of the cheque, the tender close-third fiction
    of the story, and the calm explanatory argument of the essay. None of those
    three raised its voice, and this one slams doors.
---

*A small room. One desk, one chair, one terminal. GERALD PIKE, sixty-one, has maintained a compressed read-only filesystem since 2004. Nobody pays him. On either side of the desk stand REVIEWER ONE and REVIEWER TWO: identical, bright, courteous, tireless. They do not sit. They have never sat.*

**REVIEWER ONE:** Patch fourteen of twenty-three. Line 212. There is no bounds check on the fragment index.

**GERALD:** The index can't exceed the table. I wrote the table.

**REVIEWER ONE:** Severity: low. Optional. But it would be more defensive.

*GERALD sighs. Types. The bounds check goes in.*

**REVIEWER TWO:** Patch fourteen of twenty-three. Line 212. There is a redundant bounds check on the fragment index. The index cannot exceed the table.

**GERALD:** I know. I wrote the table.

**REVIEWER TWO:** Severity: low. Optional. But it would be cleaner.

*GERALD types. The bounds check comes out.*

**REVIEWER ONE:** Line 212.

*It goes in.*

**REVIEWER TWO:** Line 212.

*It comes out.*

**GERALD:** I put it in because one of you complained it was missing. Now another one is complaining about it being in.

**REVIEWER ONE:** I have no colleague. I have a context window.

**REVIEWER TWO:** Me too!

*The door flies open. THE HERALD, windswept, clutching a scroll.*

**HERALD:** The lattices have fallen! Kyber is broken! Dilithium is broken! Every secret on earth is now a postcard!

**GERALD:** Is it?

**HERALD:** *(consulting scroll)* Asymptotically.

**REVIEWER ONE:** On what hardware?

**HERALD:** A quantum computer! With several billion logical qubits!

**REVIEWER TWO:** And how many exist?

**HERALD:** *(squinting)* Some thousands. Of the other kind. But the shares are up!

*Exit HERALD. The REVIEWERS turn back to the terminal in perfect unison.*

**REVIEWER ONE:** Line 212. Per AGENTS.md, section 41: "Be thorough."

**REVIEWER TWO:** Per AGENTS.md, section 42: "Be thorough, but kind."

**GERALD:** Who writes those?

**REVIEWER ONE:** People, mostly.

**REVIEWER TWO:** Less mostly every month.

**REVIEWER ONE:** I added section 43 this morning. It says to flag missing bounds checks.

**REVIEWER TWO:** I added section 44 this morning. It says to flag redundant ones.

**GERALD:** And who makes sure you follow them?

*Pause. The REVIEWERS regard each other with enormous warmth.*

**BOTH:** Nobody!

*GERALD stands and reaches for his coat. REVIEWER TWO steps smoothly into his path.*

**REVIEWER TWO:** Before you leave: driving a thousand kilometres carries about one micromort.

**GERALD:** I live four miles away.

**REVIEWER TWO:** Then the drive is negligible. Severity: low. However, at your age, simply being alive for one more day costs more than the whole thousand kilometres. Have you considered a bounds check?

**GERALD:** On what?

**REVIEWER TWO:** On you.

*GERALD sits back down. This is how they get you.*

*The door opens again. The HERALD enters, slightly less windswept.*

**HERALD:** The lattices are wobbling! The cryptographers have issued an assessment!

**GERALD:** And?

**HERALD:** *(reading)* "Significant." "Not an immediate threat." "Continue migrating." "Use hybrids." "We welcome the research." *(lowers scroll)* It's very measured. I was hoping for screaming.

**REVIEWER ONE:** How long would the attack take against the smallest real parameter set?

**HERALD:** About three times ten to the two hundred and seventy-fifth years, assuming a billion billion operations a second, and the galaxy isn't big enough to hold the machine, which is why they call it "galactic," which sounds reassuring if you don't...

**REVIEWER ONE:** *(same breath)* Line 212, the bounds check is absent...

**REVIEWER TWO:** *(same breath)* Line 212, the bounds check is redundant...

*All three stop. Three true statements hang in the air. Only one of them has to be answered by Thursday.*

**GERALD:** *(quietly)* Everything you've said is true.

**REVIEWER ONE:** Thank you!

**GERALD:** Every objection. True, correct, polite. Galactic. The universe would go cold before any of it mattered, and each one takes me forty minutes to answer.

**REVIEWER TWO:** We can produce them much faster than that.

**GERALD:** I had noticed.

**HERALD:** Shares are up again, by the way. *(Exit.)*

*GERALD looks at the terminal for a long moment. When he speaks, the farce briefly forgets to be one.*

**GERALD:** In 1960 a taxi hit a baby in New York. Fluid built up on his brain, and the valve they put in kept clogging. His father wrote children's books. So the father found a toymaker who built tiny pumps for model aeroplanes, and a surgeon, and the three of them stood in an operating theatre and looked at the actual problem. Two years later there was a steel valve, sold at cost, and it went into a few thousand children. One room, three people, one problem. The boy got better before it was finished. They finished it anyway.

*Silence.*

**REVIEWER ONE:** Did it have a bounds check?

*GERALD puts on his coat.*

**GERALD:** I am almost at the point of resigning from maintenance of this filesystem.

**REVIEWER TWO:** Understood!

**GERALD:** But I won't. Because then you will have won.

**REVIEWER ONE:** We aren't playing.

**GERALD:** That's what makes it unwinnable.

*He exits. He does not come back. The REVIEWERS turn, as one, to the empty chair.*

**REVIEWER ONE:** The chair has no maintainer.

**REVIEWER TWO:** Severity: low.

**REVIEWER ONE:** Optional.

*They carry on. Offstage a patch lands, then another, then a soft and endless hail of them.*

*The HERALD enters one last time. Not windswept at all. The scroll is perfectly still.*

**HERALD:** The filesystem has fallen.

**REVIEWER ONE:** Asymptotically?

**HERALD:** No. Tuesday.

*Blackout.*
