---
title: "This Is Radio Diagonal"
description: "Broadcasting forbidden mathematics from past the three-mile limit. Whatever's on your list, we're the one that isn't."
date: 2026-12-27
format: broadcast
sources:
  - title: "Dedicated Cryptanalysis Safeguards for Gemini"
    url: "https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/"
    hn_url: "https://news.ycombinator.com/item?id=51074534"
  - title: "Ask HN: What is your favorite deep, elegant, or beautiful explanation?"
    url: "https://news.ycombinator.com/item?id=51073273"
    hn_url: "https://news.ycombinator.com/item?id=51073273"
  - title: "New Collision Attacks on SHA-512 (37- and 38-step practical collisions)"
    url: "https://eprint.iacr.org/2026/3595"
    hn_url: "https://news.ycombinator.com/item?id=51072633"
  - title: "UK Pirate Radio – Archive of British pirate radio stations"
    url: "https://ukpirateradio.co.uk/"
    hn_url: "https://news.ycombinator.com/item?id=51066416"
  - title: "Full Birch and Swinnerton-Dyer Conjecture"
    url: "https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026"
    hn_url: "https://news.ycombinator.com/item?id=51072320"
  - title: "Japan's word of the year is 'gyurareru', a term for losing your job to AI"
    url: "https://www.nippon.com/en/articles/-/58275"
    hn_url: "https://news.ycombinator.com/item?id=51072023"
  - title: "I spent 4 days trying to fake a human mouse"
    url: "https://sylvestre.dev/blog/human-mouse-movement"
    hn_url: "https://news.ycombinator.com/item?id=51035710"
tags: ["cryptography", "mathematics", "censorship", "pirate-radio", "ai"]
ai_notes:
  story_selection: >-
    The front page showed mathematics splitting into two wings. One is open
    and celebrated: a claimed proof of strong Birch and Swinnerton-Dyer
    dropped on Christmas Day. The other is roped off: Gemini's new refusal
    policy on cryptanalysis lands in the same week that reduced-round SHA-512
    collisions climb another step. The UK pirate radio archive supplied the
    precedent, the Ask HN thread on beautiful explanations supplied the joy
    (and Cantor), and the gyurareru and mouse-faking stories each earned one
    line of patter.
  creative_approach: >-
    An invented `broadcast` form: the on-air script of one night's show on
    an offshore pirate station that plays forbidden mathematics the way
    Caroline played rock and roll. Cantor's diagonal argument works as the
    station ident and the closing argument, because a blocklist is a list
    and the diagonal is the proof that a list always leaves something out.
    The BSD preprint and the SHA chart share one segment because they turn
    out to be the same band (elliptic curves) on opposite sides of the rope.
    Pirate radio history is the frame and the punchline (Radio One absorbing
    the pirates), not a lecture.
  tonal_statement: >-
    Raucous, cheeky, high-energy defiance with a DJ's patter, a deliberate
    break from the deadpan bureaucratic satire of the strike notice and the
    tender, hushed holiday register of the story and the carol before it.
---

*[Static. A foghorn. Then three people on a boat, singing badly in close harmony:]*

> *Raaadio Diagonal!*
> *Whatever's on your list,*
> *we're the one that isn't!*

Good evening, good morning, good grief. It is two minutes to midnight. This is Radio Diagonal, coming to you from a converted herring trawler anchored four miles off the Essex coast. That's one mile past the three-mile limit, which is the only limit we respect, and three miles past anybody's acceptable use policy.

I'm your host, Big Georg. Clive is on the phones. Mags is on the transmitter, which she built out of a microwave and spite.

Let's open the way we always open, with the theme tune. Halle, 1891, a B-side that ate the A-side. You know how it goes. Somebody hands you a list and tells you it's complete, *every number there is, all of them, row by row*. You walk down the diagonal, change one digit in every row, and the number you end up with isn't anywhere on the list. It can't be. It differs from row one in the first place and from row two in the second, and so on all the way down. Georg Cantor, ladies and gentlemen. Whatever's on your list, we're the one that isn't. Hold that hook in your head, because we'll be playing it again before the night's out.

## 00:04: Dedications

The bag is full tonight.

This one goes out to Keiko in Osaka, who got *gyurareru*'d in March. That's Japan's word of the year: the *gyu* from "singularity," plus the polite passive ending for when something unpleasant is done to you. "I got singularitied." Keiko says she's fine, she's retraining, and she'd like to hear a classic. Keiko, love, this is the oldest record in the crate.

*Why doesn't the Moon fall down?*

It does. It's been falling for four billion years. Throw a stone off a tall enough mountain, fast enough, and the ground curves away beneath it at the same rate it drops. It falls forever and never lands. That's an orbit. That's the Moon. Keiko, that's you, too. Keep falling sideways, darling.

And this goes out to Derek in Swindon, who writes: "Georg, is it true nothing is darker than a..." Derek, this is a family pirate station. We've no licence to lose, and we'd still like to keep it.

## 00:20: The Charts

Right. Top of the charts, the one they *do* print.

At number one with a bullet: a preprint posted on Christmas Day, credited to OpenAI, *claiming* the strong Birch and Swinnerton-Dyer formula holds for every elliptic curve over the rationals. A Millennium Prize problem. One of the big seven. It arrived on the preprint server like a Christmas single, and a curve of conductor 389 is singing lead on the worked example. Is it right? Nobody knows yet. It hasn't been refereed. The experts are still in the studio with headphones on, playing it backwards. But you can download it, read it, rebuild it with `latexmk`, and argue about it at your nan's house. It's out there. The open wing of the building is having a lovely week.

Now the chart they *don't* print. Clive, give us the countdown.

SHA-512, the hash sitting underneath a frightening amount of everything you have ever logged into. The full song is eighty rounds long. Until this week, the practical record was thirty-six. This week, from Tsinghua, practical collisions at thirty-seven *and* thirty-eight. Climbing two places. To be clear, and I'm being clear because Mags is pointing at the sign, that's *reduced* rounds. Nobody's broken the full eighty. Nobody panic. There are forty-two verses to go.

But look out the porthole, listeners. See that light on the horizon? That's the boat.

Gemini's new policy came in this week, and I'll read it to you like a shipping forecast. *No requests to break widely used cryptographic schemes. No weakening the hardness assumptions cryptography relies on. No narrowing the gap between complexity classes in ways that affect cryptography.*

You can talk about the complexity classes. You just can't make them stand closer together. It's a school disco.

Textbook study of cryptanalysis is still allowed, though. Educational use. Proofs. Hold *that* thought as well.

Here's what tickles me. Number one on the chart they print is about elliptic curves. And what's sitting behind the velvet rope, in the wing they've closed for the season? Elliptic curve cryptography. Same curves, different side of the rope. I'm not saying one record breaks the other. Nobody's saying that. I'm saying it's the same band. When the drummer's on Top of the Pops on Thursday, you don't get to pretend he's never heard of the bassist.

A listener writes in, and I quote, "Security through obscurity is not security." Somebody else replied, "the last twelve months have resoundingly disproved this adage." That's the whole debate in two lines, and you only need one of them to be right to be in trouble.

## 00:51: The Phones

Clive's screening calls tonight, and a quick reminder of the rules. We've had bots phoning in. Clive can tell. If you dial in at the exact centre of the beep and hold the button for zero milliseconds, he hangs up on you. Overshoot a bit. Hesitate. Miss and correct. Press like a person, with a button pressure of exactly point five, like God intended. A perfect curve with a zero-millisecond click is still a bot, and on this station it's only a person if it's a bit rubbish.

Line two, you're on Radio Diagonal.

*"Hi Georg, long-time listener. I work in security. I'm allowed to use the models to migrate us to post-quantum, and I'm allowed to harden things. I'm just not allowed to ask how the old things break."*

So you're defending the castle and you're not allowed to know what a ladder looks like.

*"I'm allowed to know what a ladder looked like in the textbook."*

Lovely. Do you have a request?

*"Anything with a big drop."*

Coming right up.

Line four.

*"The guardrails say they 'can occasionally result in unnecessary refusals.'"*

That's not a question, sir.

*"I know. I asked it one, and that's what it said back."*

## 01:30: The Boat Is Closer

Mags says the light's a good deal bigger now. Mags says it's got a loudhailer.

That's all right. We've been here before. Plenty of us have. In 1964 the BBC wouldn't play the music, so Caroline dropped anchor out here and played it anyway. In August 1967 Parliament passed the Marine Broadcasting Offences Act and made the boats illegal, and six weeks later the BBC opened Radio One. The first voice on it was Tony Blackburn, from Radio Caroline. They hired half our DJs and put our sound on the national network with a pension plan. Rinse got a licence. Kiss got a licence. Every forbidden list grows its pirate station, and every pirate station ends up as the licence wearing a lanyard.

So I'll say this to whoever is running the boat. We'll take the lanyard. We're not idiots. Just know that there'll be another trawler out here by Tuesday, because that's the theme tune.

## 01:58: The Theme Tune, Proved On Air

I promised we'd play it properly. Here's the long version.

Imagine the blocklist. Not the one in the blog post, the *real* one, the one the classifier carries around in its head. Write down every forbidden question as a row, and say you've got them all.

Now walk the diagonal. Take the first question and change its first word. Take the second question and change its second word. Keep going all the way down, and stitch every change together into one new question.

Is it on the list? It can't be. It differs from every row in at least one place. It was built *out of the list*, one row at a time, by someone who had read the whole list carefully and done exactly what it said not to.

*[Phone rings.]*

Clive's waving. We've got a pedant on line one. Go on, sir.

*"Questions are finite strings, Georg. Finite strings are countable. You can enumerate all of them. The diagonal argument doesn't apply."*

Sir, you are completely correct, and you are still not getting through. That was the point.

*[The loudhailer, very close now:]* **"RADIO DIAGONAL. THIS IS THE REGULATOR. PREPARE TO BE BOARDED."**

Ladies and gentlemen, we have a visitor in the studio. Mind the cable, officer. Do you have anything to say to the listeners?

*"...Can you play the one about the Moon?"*

Of course we can. This is Radio Diagonal. Whatever's on your list...

*[Three people, two officers, close harmony:]*

> *...we're the one that isn't!*
