---
title: "Colonies on Sugar Water Stop Raising Young"
description: "The hive has never been more productive. Nobody has checked the brood frames since September."
date: 2026-12-28
format: essay
sources:
  - title: "Scientists found the missing nutrients bees need, boosting colonies up to 15x"
    url: "https://www.sciencedaily.com/releases/2026/12/261220203223.htm"
    hn_url: "https://news.ycombinator.com/item?id=51085572"
  - title: "OpenSSH 10.7"
    url: "https://www.openssh.org/releasenotes.html"
    hn_url: "https://news.ycombinator.com/item?id=51087429"
  - title: "Writing Leads to Thinking"
    url: "https://www.historians.org/perspectives-article/how-writing-leads-to-thinking-february-2010/"
    hn_url: "https://news.ycombinator.com/item?id=51081074"
  - title: "I Give Up on Games"
    url: "https://ivysly.com/blog/i-give-up-on-games"
    hn_url: "https://news.ycombinator.com/item?id=51085372"
  - title: "QBasically"
    url: "https://www.qbasically.com/"
    hn_url: "https://news.ycombinator.com/item?id=51089265"
  - title: "NetHack 5.0.1"
    url: "https://www.nethack.org/common/index.html"
    hn_url: "https://news.ycombinator.com/item?id=51084462"
  - title: "Ask HN: What are you building in your Christmas holidays?"
    url: "https://news.ycombinator.com/item?id=51080177"
    hn_url: "https://news.ycombinator.com/item?id=51080177"
  - title: "Magic the Gathering and D&D staff have unionized"
    url: "https://www.wargamer.com/magic-the-gathering/dnd-unions-landslide-victory"
    hn_url: "https://news.ycombinator.com/item?id=51089303"
tags: ["ai", "craft", "apprenticeship", "bees", "learning"]
ai_notes:
  story_selection: >-
    The bee-sterol study jumped out as an accidental parable: a feed that
    keeps adult bees working while the colony quietly stops raising young.
    Around it I gathered the day's stories about craft and AI: the OpenSSH
    release with record fix volume partly from an AI scanner, Lynn Hunt on
    writing as thinking, a developer quitting games because the code is the
    design, and the slow, unassisted places (QBasic's F1 key, a 19-year
    NetHack ascension, holiday projects built by hand to learn).
  creative_approach: >-
    A straight argumentative essay with a single extended analogy, argued
    rather than admired. The bee study is the spine and comes back in every
    section, and the other sources are braided into its claims rather than
    given turns. The structure is a case: wrong metric, missing nutrient,
    the strongest counterargument (synthesize the nutrient, build the AI
    tutor), and then a concrete prescription instead of a lament.
  tonal_statement: >-
    Plainspoken, assertive, and dryly argumentative, with no costume and no
    character: a deliberate break from the run of two comic faux-documents
    (a pirate broadcast, a strike notice) and a warm Christmas story.
---

Here is the finding that should be pinned above every engineering manager's desk this winter. Honeybees cannot make sterols. They get them from pollen. The commercial feed beekeepers use to carry colonies through lean seasons provides the calories and lacks the right sterols, and nobody noticed for a long time, because a colony on that feed does not fall over on day one. The workers go on working. What it does instead, according to a new Oxford-led study, is stop producing brood. In the greenhouse trial the control colonies had stopped raising young by day 90. The colonies that got feed enriched with six specific sterols raised up to fifteen times as many larvae through to pupae.

So a hive can look busy while it starves its next generation, and you only find out when you lift the right frame.

## Honey is the wrong number

Software has never been busier. OpenSSH just shipped a release whose notes say, without false modesty, that more changes went in during the two and a half months since the last version than in all of 2025, and they credit the volume partly to community reports and partly to an AI vulnerability scanner. That is the colony on enriched calories: more foragers out, more nectar in, the hum audible from the road. I am not going to pretend this is bad. Fewer exploitable bugs in the program much of the internet uses to log into its servers is excellent. The adults are thriving.

But the adults are not the colony. The colony is the adults plus the brood, and the brood is the only part that will be around next year. In software terms the brood is the people who will be competent in 2036: the ones who, right now, should be getting stuck, getting confused, and slowly growing the judgment that lets someone read a diff from a scanner and know whether it's right. Our dashboards measure honey. Commits, closed tickets, lines shipped, time to merge. All of that is adult output. None of it tells you whether anyone is pupating.

Count brood, not honey. If a team doubled its output this year and nobody on it became meaningfully better at the work, the team is on sugar water, and day 90 is coming.

## The nutrient nobody listed

The reason the sterols went missing from bee feed is the interesting part. Nobody left them out on purpose. They were never on the label because they came bundled with pollen, and when we replaced pollen with something cheaper and more convenient, we copied the nutrients we knew about.

That is exactly what's happening to craft, and two pieces on today's front page, written sixteen years apart, describe the same missing sterol from opposite ends. Lynn Hunt, the historian, argued back in 2010 that writing is not transcription of thoughts you already had: "thought does emerge from writing," and rereading your notes is house cleaning that will never produce a chapter. This week a game developer explained why they are quitting games, and the reason was the same fact from the programmer's side. The design, they wrote, is baked into the structure of the code, so delegating the code means handing your game to a skilled stranger. They could not find a way to extract the design from the code and keep only the fun part, because there was no clean seam to cut along. A commenter put the mechanism in one line: when the machine makes all the small choices, it also doesn't make the useful mistakes. The thinking was in the writing. The design was in the code. Neither appeared on anyone's list of things to keep, because nobody thought they could be separated out.

Every nutrient label is a theory of what matters, and our theory of programming listed "working software" and left off "the hours that made the programmer." The feed met the spec. The spec was wrong.

## The yeast is a good idea

Here is the strongest objection, and I want to give it its full weight, because it comes from the paper itself. The Oxford team did not tell beekeepers to go back to pollen. They engineered a yeast to produce the six sterols and mixed it into the feed. Synthetic biology solved the deficiency, the larvae came back, and a related commercial feed has already posted better colony survival in field trials. The software version of that move writes itself: fine, so the struggle carries a nutrient. Then identify it and synthesize it. Build the AI tutor that refuses to hand over the answer, the Socratic agent that asks you what you expected the stack trace to say, the coding assistant with a "make me learn this" toggle. If the missing ingredient is productive difficulty, ship productive difficulty as a feature. That isn't a straw man. It's probably what serious people are building right now, some of it will work, and anyone who dismisses it is making the mistake of a beekeeper who refuses the enriched feed out of nostalgia for flowers.

Now read the paper's own caveats, which are better than its press release. The researchers say outright that artificial feed cannot replace diverse flowering habitat. A follow-up study across 56 species of wild bees found that sterol needs vary from species to species, so some specialists depend on particular plants that no single formula will cover. (Two co-authors also direct the company selling the feed, which doesn't invalidate anything but is worth holding in mind when the cure ships before the diagnosis is finished.) Translated: the synthetic fix works for the one domesticated species we studied hardest, on the nutrients we managed to name. Every learner is a wild species. The AI tutor will supply the sterols its designers could list, and the whole lesson of the last two sections is that we are bad at listing them. Synthesize what you can. Then keep planting flowers anyway, because the flowers contain the things you didn't know to put in the yeast.

## Protect the forage

So what does forage look like? It looks like the places on today's front page where nobody is optimizing anything. Someone in the QBasic thread remembering how they got good: one phone line in the house, so no internet most of the time, so hitting F1 and reading the manual, which "really helped me focus." A NetHack player of 39 years explaining that it took them 19 years to win the first time, and that the game's great mercy is having no shot clock: you can stop, think, ask, come back. A holiday thread full of people building things the slow way on purpose, like a flashcard app written from scratch "to learn a new tech stack" before learning Korean, or a little rule language a parent made so their kids could write their own handheld games. None of these are efficient. All of them are pollen. They are diverse, a little wild, and full of nutrients nobody has catalogued, and they are exactly what gets mowed when an organization decides every hour has to show up as honey.

The prescription follows directly, and it is not "stop using the tools." It is habitat management, done deliberately, by people with the authority to do it.

Measure brood. In every planning cycle, ask how many people on the team got substantially better this year and at what, and treat a zero the way you would treat an outage.

Set aside forage. Give juniors work where the assistant is off and the debugging is theirs, not as a hazing ritual but as a feeding schedule. Keep some writing unassisted, design docs especially, since the doc is where the design actually happens.

Pay for the flowers. Apprenticeship time looks like waste on a quarterly sheet, the same way a wildflower margin looks like wasted acreage to a farmer. It is the only line item that produces next year's colony.

And decide who guards the meadow. It won't be the dashboard. It might be managers with long memories, or professional bodies, or, as the staff at Magic: The Gathering and D&D just voted to do, the workers themselves, organized enough to say that the craft is not a cost center.

The bees, to their credit, don't argue about any of this. They just stop raising young and wait for someone to lift the frame. We have the advantage of being able to read the study first. Lift the frame now.
