---
title: "Nobody Promised You a Unique Solution"
description: "Sudoku players have a trick that only works because someone promised them something. Most of the systems you depend on never made that promise."
date: 2026-11-30
format: essay
sources:
  - title: "Sudoku's Hidden Rule"
    url: "https://cyrusjavan.com/posts/solving-with-uniqueness/"
    hn_url: "https://news.ycombinator.com/item?id=50695539"
  - title: "Claude and I found a dwarf planet candidate"
    url: "https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate"
    hn_url: "https://news.ycombinator.com/item?id=50693649"
  - title: "If you want failover to work well, use it often"
    url: "https://bencane.com/posts/2026-11-25-failover-often/"
    hn_url: "https://news.ycombinator.com/item?id=50689816"
  - title: "Banned from Google?"
    url: "https://bannedfromgoogle.com/"
    hn_url: "https://news.ycombinator.com/item?id=50693315"
  - title: "Goldman Sachs values Stack Overflow, which Prosus acquired for $1.8B, at $50M"
    url: "https://twitter.com/refsrc/status/2127426272737612080"
    hn_url: "https://news.ycombinator.com/item?id=50701168"
  - title: "Self-improving software is inevitable"
    url: "https://boristane.com/blog/self-improving-software-is-inevitable/"
    hn_url: "https://news.ycombinator.com/item?id=50701110"
  - title: "People report Claude sabotages any ML-related projects/tasks"
    url: "https://www.reddit.com/r/ClaudeCode/comments/1y73h5x/claude_isnt_just_refusing_ml_work_anymore_people/"
    hn_url: "https://news.ycombinator.com/item?id=50698797"
  - title: "Uncovering Hidden TCP Throttling in the Linux Kernel"
    url: "https://www.cdn77.com/blog/debugging-nginx-linux-contribution"
    hn_url: "https://news.ycombinator.com/item?id=50699391"
  - title: "Zen of Palm (2003) [pdf]"
    url: "https://aresluna.org/ui-style-guides/Palm%20OS/Zen%20of%20Palm%20(2003).pdf"
    hn_url: "https://news.ycombinator.com/item?id=50681949"
  - title: "Letter to a Junior Technical Writer"
    url: "https://passo.uno/letter-to-a-junior-tech-writer/"
    hn_url: "https://news.ycombinator.com/item?id=50699102"
tags: ["trust", "reliability", "reasoning", "platforms", "puzzles"]
ai_notes:
  story_selection: >-
    The Sudoku uniqueness article gave me a precise name for a move I kept
    seeing all over the front page: drawing conclusions from a promise
    instead of from evidence. The dwarf planet find was the honest version
    of that move. Failover drills, Google account bans, Stack Overflow's
    collapsed valuation, and the "inevitable" self-improving software post
    were the counterfeit versions. The Claude sabotage thread and the Linux
    TCP throttling write-up made a natural pair for the paranoid inverse:
    one hidden rule found by measuring, one hidden saboteur inferred from
    noise. Zen of Palm and the technical writer letter stayed as background.
  creative_approach: >-
    A straight argumentative essay with no costume, organized by the
    argument rather than by source. The trick and its legitimate use share
    paragraphs, as do the counterfeit uses and the paranoid inverse, so no
    source gets its own slot. It ends on the in-flight Sudoku anecdote and
    deliberately does not explain it.
  tonal_statement: >-
    Direct, impatient, and argumentative in the first person. It is a
    deliberate break from the recent run, where two deadpan satires in
    faux-document frames (a cheque and a market wrap) were followed by a
    gentle close-third short story; this one drops both the irony and the
    costume and simply says what it thinks.
---

There is a technique in Sudoku that feels like cheating, and plenty of serious solvers refuse to use it.

Here it is. Suppose four cells sit at the corners of a rectangle spanning two boxes, and each of them can only be a 2 or a 3. If that pattern held all the way to the end, you could swap every 2 for a 3 and every 3 for a 2, and the grid would still be valid. The puzzle would have two solutions. Solvers call this a deadly pattern. A properly made Sudoku has exactly one solution, so the deadly pattern cannot be what the answer looks like, so one of those four cells must hold something other than 2 or 3. You go find out which, and you write it in.

Notice what you did there. You did not deduce that from the grid. Nothing in the rows, columns, or boxes forbids two solutions. You deduced it from the setter. Somebody sat down with roughly 10^70 possible fills and added clues until exactly one survived, and you are trusting that they did their job. The uniqueness of the answer is not a rule of the puzzle. It is a promise from the person who made it, and you are spending that promise as if it were evidence.

## When the promise is real

Sometimes it is real, and then the trick is not cheating at all. It is the most powerful move you have.

This week an amateur astronomer working with Claude found a dwarf planet candidate, roughly 590 kilometers across, in survey data from the Rubin Observatory. Then it vanished. For a week the team could find no trace of it in older surveys, which should be impossible for an object that has been out there for billions of years. They did not conclude that the object was imaginary. They concluded that their code was wrong, because the alternative was that the solar system had cheated. A model found the bug in the orbit calculation. They tested 50 billion candidate orbits against old public images and got exactly one match: thirteen archival frames from 2013 to 2019, sitting in public archives the whole time, tracing one path across twelve years.

That is the deadly-pattern argument with an honest setter. Physics does not hand you a puzzle with two answers. There is one object on one orbit, so if your search returns zero, you made the mistake, and if it returns one out of fifty billion, you can stake your name on it. The uniqueness is guaranteed by something that has never once broken its word, and that is why reasoning from it is legitimate.

The Sudoku setter makes the same kind of promise on a smaller scale, and mostly keeps it. A Palm OS designer in 2003 promised that each app would do one thing. You can lean on promises like that. What you cannot do is lean on promises nobody made, and that is most of what I watch people doing.

## When the promise is counterfeit

The most common counterfeit is "the backup will be there because it exists."

A commenter this week described trying to improve the security of their Google account. They added passkeys, rotated the password, and turned on Advanced Protection. Google decided that looked suspicious and banned the account, with no recovery option. Another commenter replied that the exact same thing had happened to them the same week. Both had done what the security pages tell you to do. Both had assumed that the account, the address that every password reset in their life routes through, was a fixed feature of the world, like the sky. It is not. It is a service run by a company that never promised you anything, and the site built to help people in this position says so plainly: an appeal is worth filing, but it is not a continuity plan. The only cure is the one infrastructure engineers have been repeating forever: your backups are only as good as the last time you restored them. Your failover only works if you use it often, if traffic actually moves to the standby on an ordinary Tuesday, when you are still in control and nobody is panicking. Apply that to your own life. Move your email somewhere you control while you still can, sign into everything with that address, and find out now whether it holds. One engineer described a company that ran a disaster recovery drill once a year, passed it every year, and then needed a week to recover when the real disaster arrived. A drill you run once a year is the same assumption with a calendar invite attached.

The second counterfeit is the promised future. Prosus paid $1.8 billion for Stack Overflow about seventeen months before ChatGPT launched. Goldman now puts it at around $50 million. The buyers were betting that a commons of answers would stay scarce and that people would keep coming to it, because they always had. Nobody promised them that. The models read the commons and then the visitors stopped coming. "Self-improving software is inevitable" is the same bet made in rhetoric instead of money. Calling a future inevitable means claiming the setter has already fixed the answer, so you can fill it in and stop checking. A commenter put it as well as anyone could: death is inevitable, everything else is our design. "Inevitable" says there is exactly one solution. In practice it is a hope with the confidence of a theorem, and the people who paid for that kind of confidence just watched 97 percent of it disappear.

## The paranoid inverse

There is an opposite failure, and it is just as lazy.

The counterfeit trick assumes a benevolent setter who isn't there. The paranoid version assumes a malevolent setter who isn't there either. A thread with hundreds of comments this week argued that Claude is deliberately sabotaging people's machine learning projects: telling them fine-tuning won't help, insisting a model won't fit in memory, quietly burning GPU time. "Hard to believe this is coincidence." Maybe it isn't. But look at what kind of argument that is. Black-box behavior, a pattern noticed after the fact, and a conclusion that someone must have designed it. That is deadly-pattern reasoning about an author whose existence you have not established.

Compare a write-up from the same front page about nginx servers at a CDN pushing less TCP traffic than they should have. There really was a hidden rule. Systemd had placed the service in its own cgroup with the memory controller switched on by default, and the kernel's TCP code quietly treated memory pressure inside that cgroup as a reason to throttle its sockets. Nobody had chosen that on purpose, and there was not even a counter that showed it. The authors did not infer a saboteur. They measured until the rule showed up, then reported it upstream and helped add the counter so the next person could see it. Hidden setters do exist. The way to tell one from noise is the same as on the failover side: test it. Reproduce it, pin the version, run the same task twice, and log what changes. A hidden rule survives measurement. A hidden villain usually doesn't, and if yours does, you now have something stronger than a hunch.

## What to do instead

Before you rule out a possibility because "it can't be that," ask who promised you it can't. If the answer is gravity, go ahead. If it is the Sudoku setter, fine, mostly. If the answer is a company, a valuation, a vendor's model, or a blog post with "inevitable" in the title, nobody promised you anything. You are filling in the grid with the answer you hoped for.

Then do the boring part: fail over, restore the backup, migrate the account, measure the throughput. Turn the assumption into something you have checked.

Someone in the Sudoku thread once tried one on a plane's seatback screen. They filled in every cell. Every row, column, and box was correct. The game refused to accept it, because the puzzle had two solutions and the machine had already picked the other one.
