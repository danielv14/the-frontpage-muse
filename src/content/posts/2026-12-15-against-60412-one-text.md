---
title: "Against: 60,412 (One Text)"
description: "Two nights before the vote, a council aide has to turn the mail into a number. Her mother is somewhere in the pile."
date: 2026-12-15
format: story
sources:
  - title: "Amazon is stealing your voice"
    url: "https://www.ericdidierbolton.com/amazon-is-stealing-your-voice/"
    hn_url: "https://news.ycombinator.com/item?id=50906896"
  - title: "Ask HN: How do I stop getting dumber"
    url: "https://news.ycombinator.com/item?id=50906074"
    hn_url: "https://news.ycombinator.com/item?id=50906074"
  - title: "MacBooks can feel what you type: read keystrokes from the built-in motion sensor"
    url: "https://github.com/ds-kimi/keytremor"
    hn_url: "https://news.ycombinator.com/item?id=50896804"
tags: ["fiction", "democracy", "authorship", "automation"]
ai_notes:
  story_selection: >-
    The spine is Amazon's in-app "Contact your City Council member"
    form: a locked letter against New York's delivery bill that produced
    tens of thousands of identical emails in a day and a half, and an
    HN thread arguing over whether 60,000 copies of one letter are
    60,000 voices or one. A junior developer asking HN how to stop
    getting dumber while agents do his work became the protagonist's
    own condition. The MacBook motion-sensor keylogger supplied one
    physical image of a person being present at a keyboard.
  creative_approach: >-
    The question was practical: what counts as a person saying
    something, when the words arrive pre-drafted and the send button
    is the only part a human touches? Somebody at the receiving end has
    to answer that with a number, so the story stays with her, a
    junior legislative aide for a fictional council member, on one
    night. Third-person close with a plot. The other sources happen to
    her inside the same scenes and never get beats of their own. Her
    agent-written dedup script, which she can't fully read, means she
    can't tell whether the script is broken or the definition is. The
    phone call with her mother gets the most room and is meant to stay
    funny and unresolved. The piece ends on the tally, which comes out
    one off from the title.
  tonal_statement: >-
    Dry, exact, deadpan third-person fiction with real stakes under it.
    It moves away from the last three posts (a polemical broadside, a
    warm-comic affidavit and a stand-up set), all of which were
    first-person persona performances.
---

The number Dev wanted by eight a.m. was one number, and Priya had four.

She had them in four tabs. The first was the raw count from the constituent inbox: 61,104 messages since Thursday about Intro 518, the delivery bill, which was up for a vote on the seventeenth. The second was the count after the dedup script, and that one she liked: the letter against, received 60,412 times, had gone in as 60,412 rows and come out as one. The third tab was everything else. The fourth was a blank document titled MEMO TO THE MEMBER, and its cursor had been blinking at her since nine.

The letter against began *As your constituent, I urge you to protect the delivery services New Yorkers rely on*. It was four sentences long. She knew it by heart now, the way you know a song from a pharmacy. Every copy had come through the same form in the same app, with nothing changed but the name at the bottom, because nothing else could be changed. Office practice was older than Priya: one copy goes in the Member's folder, and the count goes on top of it. Sixty thousand people had pressed a button. The Member would read the four sentences once and see the number, and in Priya's view that was roughly what the people pressing the button had paid for.

The trouble was in the third tab.

Around six p.m. a second wave had started. They weren't copies. *As someone who lives in your district, I'm asking you to safeguard the deliveries our neighborhood depends on.* Then: *Speaking as a resident, I hope you'll defend the delivery options so many of us count on.* The same four sentences had been run through something that never got tired, and they were arriving at about one a second. None of them matched the original, so the dedup script let every one through as unique. The third tab had climbed to 9,000 and was still going.

Priya opened the script. It was 140 lines long. She had asked for it on Friday, in one sentence, and her assistant had written it in about the time it took her to refill her water. She had run it, it had worked, and she had said thank you to it, which she now found embarrassing. She scrolled down to a function called `normalize_body` and found a regular expression she could not read. She could tell it did something to whitespace, and it might also do something to punctuation. Further down there was a threshold, `0.92`, with a comment: `# tuned for near-duplicates`. She didn't know who had tuned it, or against what.

So she couldn't say whether the script was wrong. It might be fine, and the letters might really be different letters. Maybe *safeguard* was not *protect* and *count on* was not *rely on*, in which case nine thousand people had each said something slightly their own and she ought to count them that way. Or the script was broken and all of this was one letter. Or the script was fine and the definition was broken, and what made a letter a letter had never been the words.

Her old job had been answering the phone. Back then she would have known.

She typed *how do I tell if two letters were written by the same* and deleted it. She got as far as typing her question to the assistant and stopped. If it told her, she would have to take its word for that as well.

At 10:40 she stopped trying to settle it and went digging instead, sorting the 60,412 by street, because Dev liked a map. Her own block came up, and so did her mother's building, and there in the list was Meena Raman, with the four sentences, sent Saturday at 2:17 p.m. from the app.

She called. Her mother picked up on the first ring the way she always did, as if the phone were a pot that could boil over.

"Is something wrong?"

"Nothing's wrong. Did you write to the Council on Saturday?"

A pause. "I don't think so."

"You did, though. About deliveries. Against the bill."

"Oh," her mother said. "The yellow thing."

"What yellow thing?"

"It came up over the coriander. I was trying to get to the coriander and there was a yellow thing that said five dollars per order, and a button. So I pressed the button."

"So it would go away."

"So I could get the coriander. Five dollars, Priya. Per order. Did you know that?"

"That's not what the bill does. It's not a five-dollar fee. It's about the drivers, their safety, how much the companies have to answer for when..."

"Which drivers?"

"All the drivers."

"Luis?"

Priya had no idea who Luis was.

"Luis brings the big things," her mother said. "The water. Four floors, and his knee is no good. I give him a clementine."

"Then yes. Luis."

There was a long pause. Priya heard the television, and then she heard it turned down.

"So I'm for it."

"You might be."

"Then put me for."

"I can't move you. You sent the letter."

"I pressed a button. You said yourself it's not what I meant."

"I didn't say that, I said it's not what the bill does."

"So what do you need from me? I should write a new one? I'll write a new one. What do I say?"

"You say what you think."

"I think five dollars is a lot, and I think Luis's knee. Put both."

"There isn't a box for both."

"Then what are you counting?" her mother asked, not unkindly, the way she used to ask about homework. Priya realized she was holding her breath, as if a wrong answer would be marked.

"Letters," Priya said.

"Well, I'll tell you what I think, and you put it where it goes. That's your job, no? I don't know these things. You know these things."

After they hung up, Priya sat with her laptop on her knees for a while. Earlier that week City IT had sent a notice saying the motion sensor in their laptops could feel which keys you pressed and that nobody should type passwords in public. She had laughed at it then. Now she noticed that she had typed nothing for an hour, and that the machine had felt nothing for an hour, and that her mother had typed nothing at all on Saturday. A building full of sensors would have recorded the four sentences without one trace of a person anywhere near them, apart from a thumb landing on yellow.

She closed the assistant's window. She opened MEMO TO THE MEMBER and wrote it herself, slowly. Twice she checked a word against the dictionary and not against anything else. It took forty minutes to write what it would have taken eight seconds to produce, and the laptop shook a little under every key.

At 12:52 a.m. she sent it to Dev. The last lines read:

> Against: 60,411 (one text).
> Against, reworded by machine: 9,212 and rising (one text, probably; I could not prove it either way and did not count them as letters).
> For: 312 (312 texts).
> Not yet sure, on the phone, 11:40 p.m.: 1 (five dollars is a lot; Luis's knee). Removed from Against. I have not added her anywhere else, because she has not said anything yet. She says she will write.
