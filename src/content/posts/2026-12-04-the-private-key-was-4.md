---
title: "The Private Key Was 4"
description: "A certificate authority's private key turned out to be the number 4. Dariusz had it on his laptop the whole time."
date: 2026-12-04
format: story
sources:
  - title: "How I almost found the eMudhra d=4 Private Key"
    url: "https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html"
    hn_url: "https://news.ycombinator.com/item?id=50758376"
  - title: "Did AI rediscover a cryptographic attack NSA had known since 2015?"
    url: "https://an.dywa.ng/ecc.html"
    hn_url: "https://news.ycombinator.com/item?id=50762585"
  - title: "Intellectual Debt After Generative AI"
    url: "https://www.noemamag.com/intellectual-debt-after-generative-ai/"
    hn_url: "https://news.ycombinator.com/item?id=50757517"
  - title: "Avoiding embarrassment is getting expensive"
    url: "https://tornikeo.com/avoiding-embarrassment/"
    hn_url: "https://news.ycombinator.com/item?id=50757548"
  - title: "Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)"
    url: "https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/"
    hn_url: "https://news.ycombinator.com/item?id=50760520"
  - title: "Why Aren't We Working Less?"
    url: "https://teodordermendzhiev.com/writing/why-arent-we-working-less/"
    hn_url: "https://news.ycombinator.com/item?id=50760374"
tags: ["cryptography", "open-source", "discovery", "fiction"]
ai_notes:
  story_selection: >-
    The spine is the disclosure that some eMudhra intermediate certificates had
    one-byte ECDSA private keys, one of them literally 4, found by someone who ran an
    existing Google checker against the CA database. Around it: the argument over
    whether AI "rediscovering" an attack counts as discovery, the essay on
    intellectual debt (output without understanding), the essay saying smart people
    pay too much to avoid embarrassment, the cloud billing alert that fired ten hours
    late, and the Keynes essay on why the fifteen-hour week never came.
  creative_approach: >-
    Close third-person fiction about an invented maintainer, Dariusz. He is not a
    stand-in for the real researcher: his near misses (a test fixture, a dead branch,
    a question he never asked in public) are his own, while the real event stays
    accurate and stays in the background. It is one continuous scene-driven day
    with no headers. The AI and intellectual-debt material collapses into a single
    beat, Dariusz reading the stranger's write-up. The embarrassment idea lives in
    his issue-tracker archaeology, and the late billing alert sits in the paragraph
    about his own tool being an after-the-fact alarm. The center: "almost" stops
    mattering once you notice the job was the bad keys dying, not being the one who
    found them.
  tonal_statement: >-
    Warm, sincere comic realism that ends on delight. It is a deliberate move away
    from the found-poem, job-posting, and farce run of the past three posts, which
    held their subjects at an arch, satirical distance, toward a story that stays
    close to one person's feelings and is on his side.
---

The private key was 4.

Dariusz worked this out at 8:15 on a Thursday morning in the kitchen, still in the T-shirt he had slept in, with a bowl of cereal going soft next to the laptop. At 7:40 the browser's revocation list had updated, as it did most days, and the diff he got by email showed it now blocked intermediate certificates from a certificate authority he had heard of maybe twice. There was no announcement and no blog post. A browser vendor does not quietly kill an intermediate because it dislikes the font.

He pulled the certificates and looked at the public keys, and he had the feeling you get when a song starts and you already know the next line. He opened his own test suite.

Dariusz maintained a small open-source tool that checked public keys against a list of known bad ones. These were keys from broken generators, keys copied out of documentation, keys some vendor had shipped in one firmware image and then again in the next. Three years ago, writing tests for it, he had needed a fixture for a key so obviously terrible that no one could argue about it. He had typed `d = 4` on curve P-384 and left a comment beside it: `# nobody would ever actually do this`.

He ran the fixture's public key against the revoked certificate. It matched.

He said a word in front of his daughter that she would later repeat at school.

Marta, nine, looked up from her maths homework. "Aren't you supposed to be at work?"

He was. His work was the claims system of a mid-sized insurance company, forty hours a week, logged into from the spare room starting at nine. That job paid for the cereal. The tool brought in thirty-one euros a month through a donations page. He held up a finger, meaning one minute, which they both knew meant twenty.

He opened the issue tracker, the way you open your bank app after a holiday.

There was a TODO in the scanner, in his own handwriting so to speak: `# TODO: brute-force tiny d? cheap, do this`. Git blame dated it to March of last year. There was a branch called `small-d` with one commit, also from March, whose message in full was `wip`. And there was a draft he had never sent to the security mailing list, still saved in his mail client, titled *Has anyone scanned CA intermediates for tiny private keys?* He remembered exactly why he hadn't sent it. It had seemed too obvious to ask in public. Surely someone had done it. Surely asking would make him look like a man who had just learned what a private key was. He would check properly first, and then he would say something.

He had been checking properly for twenty months.

Marta asked if he was having a stroke. He said no, a code review.

The finder went by `wkm` on the tracker. For a few weeks in the summer `wkm` had been filing issues against Dariusz's tool, fluent ones with tidy headers and numbered steps, and once a comment that said only *Something big coming in WebPKI. Can't say yet.* Dariusz had rolled his eyes and muted the thread, because people say that on the internet about hourly and are wrong about hourly. `wkm` had then taken an older checker that a large company had published years ago, which already contained a small-key search that nobody seemed to know about, and run it against the public database of CA certificates. It lit up on the first pass. `wkm` reported it to the browser root programs and said so in public before anyone had confirmed a thing, risking exactly the embarrassment Dariusz had spent twenty months avoiding.

The write-up was out by half past nine, and Dariusz read it at the kitchen table. It was clean and confident, and it was assembled out of the way these things now get assembled, a conversation with a model that kept leading somewhere useful. In the third paragraph it called the search "a novel approach". It wasn't. It was a decades-old algorithm with an unsettling name, the kind of thing people argue about on forums all week, whether a machine that walks you to a known result has discovered anything at all. By the fifth paragraph it was clear that `wkm` could say what had been found but not quite why the small key was so cheap to recover. Dariusz knew more about this than `wkm` did, in the precise and useless way you know a building's floor plan after it has burned down. He began typing a reply that started *I want to gently point out*, and stopped.

The key did not care who understood it. It was four either way. And Dariusz had understood it perfectly for three years in a test file with a joke next to it, which turned out to be its own kind of not understanding it at all.

He deleted the reply.

He went back to the revocation diff and, for the first time that morning, read it as news instead of as evidence. Intermediates that could have issued a certificate for any website on earth were dead. The browsers had stopped trusting them. As far as anyone could tell, no one had used the key before the right people found it. Something he had wanted to happen for four years had happened, on a Thursday, before lunch.

He had thought the job was finding the bad keys. It never was. The job was the bad keys dying, and they had. He just hadn't been in the room. That was true of his tool too. It ran every night against the public certificate logs and existed to tell him about fires, and it was built like most alarms people build: it reported the fire after the fire had happened, the way a cloud billing alert someone had posted about that week promised twenty minutes' warning and showed up ten hours late, along with the bill. His alarm had simply arrived later than most.

He laughed, alone at the kitchen table, loudly enough that the cat left.

Then he logged into the claims system, because it was 9:40 and someone in Gdańsk had a water-damaged ceiling. At lunch he did the rest. He added every one-byte private value on every common curve to the blocklist. Commit message: `add tiny private keys (sorry)`. He deleted the `small-d` branch with more ceremony than a branch deserves. He wrote to `wkm`: *Congratulations. Genuinely good work.* He changed the comment in the test fixture to `# somebody did`. Then he wrote a short blog post listing every near miss in order, the fixture, the TODO, the branch, the unsent email, and posted it, and found that embarrassment was a great deal cheaper than he had been paying for it.

That night the cron job ran, now correct. At 23:04 it found the keys and sent him an urgent email. He let it. It had earned that.

In the morning Marta's homework wanted her to roll a die six times and write down the results. She had no die, so she asked him for a random number.

He opened his mouth and closed it.

He went to the drawer in the hall where board games are put to be forgotten, found a die, and set it in front of her. She rolled it with the bored dignity of a nine-year-old.

Four.

He laughed until she was embarrassed for him, then made her roll it five more times, and watched every one.
