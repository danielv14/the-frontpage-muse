---
title: "known_testers.h"
description: "A header file from a TV firmware repository, kept for fifteen years by people who always knew when they were being watched. Until something showed up without a name."
date: 2026-12-16
format: header-file
sources:
  - title: "Rtings discovers TV firmware mentioning their name, used to cheat during testing [video]"
    url: "https://www.youtube.com/watch?v=1Lka-hNXP74"
    hn_url: "https://news.ycombinator.com/item?id=50912948"
  - title: "AI attack tools are making margin calls on tech debt"
    url: "https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/"
    hn_url: "https://news.ycombinator.com/item?id=50914441"
  - title: "Allstate has been attacked almost continuously by AI tools"
    url: "https://www.allstate.com/serviceupdate"
    hn_url: "https://news.ycombinator.com/item?id=50921788"
  - title: "Researcher releases iOS zero-day after no response from Apple"
    url: "https://github.com/lostfnm/hotd0g"
    hn_url: "https://news.ycombinator.com/item?id=50906571"
  - title: "I figured out how to handle cell phones in my classroom"
    url: "https://jaywamsted.substack.com/p/i-dont-want-to-brag-but-i-solved"
    hn_url: "https://news.ycombinator.com/item?id=50915069"
  - title: "Pwned Rewind: Your Data Breach History in Review"
    url: "https://www.troyhunt.com/introducing-pwned-rewind-your-data-breach-history-in-review/"
    hn_url: "https://news.ycombinator.com/item?id=50917420"
tags: ["benchmarks", "goodharts-law", "security", "tech-debt", "satire"]
ai_notes:
  story_selection: >-
    The Rtings story about TV firmware that recognizes its reviewer was the spark,
    and its comment thread filled in the lineage: GPU drivers that check the process
    name, laptops that scan for benchmark software. On the same front page, AI attack
    swarms were calling in years of tech debt at Allstate and elsewhere, and a
    researcher dropped an iOS zero-day after Apple went silent. Read together, they
    looked like one story: an industry tuned to pass inspections it could see coming,
    meeting an inspector it cannot see. The teacher who solved phones by putting his
    own away first was the quiet counterexample. Pwned Rewind supplied one dry
    aside.
  creative_approach: >-
    The material is literally about code that checks who is watching, so the post is
    that code: a C header of evaluator signatures whose dated comments, written by a
    few engineers over fifteen years, tell one career's arc. The entries get more
    absurd (retail floor, state inspector, auditor, the reviewer's mother), the
    exposure arrives as a legal thread, and the final block is a failed attempt to
    write a signature for an attacker that reads every code path, test mode
    included. The form's own logic carries the punchline: a list of testers that
    cannot contain the one that matters. The ending is two TODOs and no moral.
  tonal_statement: >-
    Deadpan technical comedy with an edge that sharpens slowly, a deliberate break
    from the recent run: the tender human-scale fiction of the story and the
    affidavit, and the sincere anger of the broadside, all of them earnest and
    person-centered, where this one is machine-voiced documentation that lets the
    joke do the arguing.
---

Recovered from a firmware repository. Comments preserved as found.

```c
/*
 * known_testers.h
 * Evaluator signatures for EvalAware(tm) presentation tuning.
 * Platform: VX-series panels, all regions.
 *
 * DO NOT REMOVE. DO NOT DOCUMENT EXTERNALLY. DO NOT ASK.   -- R.M.
 */

#ifndef KNOWN_TESTERS_H
#define KNOWN_TESTERS_H

#include <stdint.h>

/* 2011-03-02 D.K.: First week on the panel team. Asked to add the
 *   reviewer's test clip so the judder filter "relaxes" when it's on
 *   screen. Isn't this the thing the GPU vendors got caught for? The
 *   driver that checked whether the process was named quake3.exe?
 * 2011-03-02 R.M.: Yes. That's why we hash the pattern, not the
 *   filename. Filenames are for amateurs.
 * 2011-03-03 D.K.: Ported the benchmark check from the laptop team.
 *   They say it's for thermals. They also say it with a straight face.
 */
#define SIG_RTINGS_JUDDER_24P     0x9f3a11c4u
#define SIG_RTINGS_BRIGHT_10PCT   0x4b0e7d29u
#define SIG_BENCH_LOOP_GENERIC    0x77c1a0f2u

/* 2012-08-14 D.K.: Added the magazine's gradient ramp. Panel now looks
 *   better in reviews than in homes. R.M. says that's the same thing
 *   as looking good. I asked what the customer sees. He said: the review.
 */
#define SIG_MAG_GRADIENT_RAMP     0x0c55e3b8u

/* 2014-05-30 R.M.: Efficiency rating uses the default test clip. Detect
 *   it, dim the backlight, publish the number. Everybody does this.
 * 2014-05-30 D.K.: Everybody does this.
 */
#define SIG_EFFICIENCY_CLIP       0x31d9f004u

/* 2016-11-02 T.O.: Sales wants store demos detected too. Fluorescent
 *   ambient + SSID "STORE-GUEST" + competitor panel within 6 m => max
 *   saturation, motion smoothing to eleven.
 */
#define SIG_RETAIL_FLOOR          0xdeadbeefu   /* yes, really */

/* 2018-02-19 T.O.: Plant recertification inspector brings the same
 *   laptop every year. We match its MAC on the plant network and the
 *   line drops to the documented speed.
 * 2018-02-20 Legal: Please do not write "the documented speed."
 */
#define SIG_STATE_INSPECTOR_MAC   0x00d861a4u

/* 2019-09-09 R.M.: The auditors arrive the first week of Q4. Every year.
 *   Same week. Same parking spot. This one doesn't even need a hash.
 */
#define SIG_AUDITOR_Q4_WEEK1      0x00040001u

/* 2021-06-11 D.K.: The magazine's lead reviewer now does the "living
 *   room" segment at his mother's house. She watches one soap opera.
 *   Added the soap's opening credits. She told him ours is the only set
 *   that doesn't make the actors look tired.
 * 2021-06-11 R.M.: Good work.
 * 2021-06-12 D.K.: I didn't mean it as good work.
 */
#define SIG_REVIEWER_MOM_SOAP     0x5e1f0a77u

/* 2025-12-03 T.O.: Breach-tracking site sent our support inbox its
 *   year-in-review. We were in four. It had confetti.
 */

/* 2026-12-14 Legal: The reviewer has published a video. Our name is not
 *   in it. THEIR name is in OUR firmware. In plain ASCII. In the strings
 *   table. Because someone left a debug log.
 * 2026-12-14 D.K.: The log line was "hi rtings :)". It was 2011. I was
 *   twenty-four.
 * 2026-12-15 R.M.: Removing the RTINGS judder target per comms.
 *   Leave the other eight.
 */
#undef SIG_RTINGS_JUDDER_24P

/* 2026-12-16 D.K.: Corporate wants a signature for the thing that hit
 *   the insurer, then the bank, then our update server (Tue 03:12).
 *
 *   Source IPs: tens of thousands, residential, none repeat.
 *   Timing: looks like Tuesday traffic.
 *   Payload: no test clip. Nothing we ever wrote a branch for. It calls
 *   everything, in order, including eval_mode_enable(), and then it
 *   reads what eval mode does.
 *
 *   It found the 2013 debug port. It used the retail-floor SSID check
 *   to get onto the store network. Every exception in this file is a
 *   door, and it is walking through them like a building inspector
 *   who doesn't need the keys.
 *
 *   The phone people are learning the same thing this week. Someone
 *   reported a hole to them in the spring, nobody answered, so he
 *   answered for them. We'd have answered faster if his MAC address
 *   were in this file.
 *
 *   It doesn't care whether we're behaving. It reads every path,
 *   including the one where we behave.
 */
#define AI_SWARM_SIG  /* ??? */

/* TODO(D.K.): My kid's teacher keeps a box for phones. Every period he
 *   puts his in first. Nobody checks. That's the whole trick.
 *
 * TODO(D.K.): Delete this file. Make normal mode the one we'd want tested.
 */

#endif /* KNOWN_TESTERS_H */
```
