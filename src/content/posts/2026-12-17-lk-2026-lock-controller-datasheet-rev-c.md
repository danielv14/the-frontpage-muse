---
title: "LK-2026 Lock Controller: Datasheet, Rev. C"
description: "A high-integrity access controller that knows exactly who you are. That is the problem it solves."
date: 2026-12-17
format: datasheet
sources:
  - title: "Tapping Don't Allow did not stop an app from accessing camera in iOS"
    url: "https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/"
    hn_url: "https://news.ycombinator.com/item?id=50924548"
  - title: "PgBouncer 1.26.2 fixes 10 CVEs, including login with the password 'MD5'"
    url: "https://www.pgbouncer.org/changelog.html#pgbouncer-126x"
    hn_url: "https://news.ycombinator.com/item?id=50928992"
  - title: "Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving"
    url: "https://news.ycombinator.com/item?id=50927980"
    hn_url: "https://news.ycombinator.com/item?id=50927980"
  - title: "Bill C-22 Creates the Data Target Ottawa's Own Threat Assessment Warns About"
    url: "https://www.michaelgeist.ca/2026/12/lawful-access-vs-cyber-security-how-bill-c-22-creates-the-data-target-the-governments-own-threat-assessment-warns-about/"
    hn_url: "https://news.ycombinator.com/item?id=50936494"
  - title: "Windscribe Is Leaving Canada"
    url: "https://windscribe.com/blog/windscribe-is-leaving-canada/"
    hn_url: "https://news.ycombinator.com/item?id=50926931"
  - title: "Own Your Phone"
    url: "https://www.ownyourphone.org/"
    hn_url: "https://news.ycombinator.com/item?id=50925154"
  - title: "Ask HN: Google disabled my company's billing mail out of the blue"
    url: "https://news.ycombinator.com/item?id=50936177"
    hn_url: "https://news.ycombinator.com/item?id=50936177"
  - title: "The end of Anna's Archive"
    url: "https://annas-archive.gl/"
    hn_url: "https://news.ycombinator.com/item?id=50924202"
  - title: "The case of the bug that caused network cards to catch fire"
    url: "https://devblogs.microsoft.com/oldnewthing/20261215-00/?p=112952/"
    hn_url: "https://news.ycombinator.com/item?id=50932698"
  - title: "Redis confirms breach: 8.4 MB of backups from 26 customer databases taken"
    url: "https://redis.io/blog/security-incident-redis-development-systems-122026/"
    hn_url: "https://news.ycombinator.com/item?id=50923985"
  - title: "Linux privilege escalation on every kernel from v4.20"
    url: "https://seclists.org/oss-sec/2026/q4/1214"
    hn_url: "https://news.ycombinator.com/item?id=50928210"
tags: ["security", "ownership", "surveillance", "consent"]
ai_notes:
  story_selection: >-
    Half of today's front page was about locks, and nearly every one of them had
    failed in the same direction. A "Don't Allow" button let the camera through. A
    password chosen to be impossible turned out to be the password. A new law asks
    companies to build access in, and the government's own threat assessment warns
    that foreign attackers want exactly that access. Meanwhile owners were being locked
    out of their billing mail, their phones and their own servers. The burning network
    cards, the kTLS escalation and the Redis backup leak rounded out a picture of
    safeguards that fail toward exposure or toward fire.
  creative_approach: >-
    Every story was about a specification that does exactly what it says and still
    betrays the person it belongs to, so the piece became a component datasheet. That is
    the one kind of document that states such things coldly and with total
    confidence. The truth table carries the thesis through its output column. Features,
    ratings and the application note each blend several stories, and Bill C-22 surfaces
    as a pin that the thermal notes later identify as a foreign-attacker input. The
    piece ends on a single erratum with no coda.
  tonal_statement: >-
    Deadpan technical comedy with a skeptical edge. It has no characters and no
    indignation, a deliberate pivot away from the eerie artifact-fiction of
    known_testers.h (header-file), the intimate close-third fiction of Against: 60,412
    (story), and the earnest moral anger of Invisible Gladness Is Not a Wage
    (broadside).
---

**Preliminary information. Preliminary information is final.**

## General Description

The LK-2026 is a high-integrity access controller for phones, databases, mail accounts, connection poolers and sovereign nations. It knows exactly who you are. That is the feature.

Legacy locks tried to admit the owner and exclude everyone else. Field data showed that owners are the largest single source of support tickets, so the LK-2026 implements the inverse. It reliably excludes exactly one party, and accepts all other inputs as configured, misconfigured or ordered.

## Features

**Multi-party access family**

- **Shared-token admission.** Grants entry to any process holding a valid permission token, regardless of whose token it is. Tokens are issued from a single shared counter, so the next one is easy to guess.
- **Hardware-verified owner rejection.** Remote attestation confirms within 40 ms that the device is running software its owner chose, and refuses service accordingly.
- **Lawful access, integrated.** Capability orders are supported on the `LAWFUL_ACCESS` pin. Disclosing that the pin exists is an offence, so it does not appear in the pinout.

**Additional features**

- Six-month metadata retention, including categories the system never previously collected
- Consent interface with **Allow** and **Don't Allow** buttons, both fully functional
- Privacy indicator LED (see Errata)

## Pin Descriptions

| Pin | Name | Type | Description |
|---|---|---|---|
| 1 | `OWNER_IN` | Input | Accepts owner credentials. Internally tied to `DENY`. |
| 2 | `ANY_IN` | Input | Accepts everything else. |
| 3 | `DONT_ALLOW` | Input | Pulled up internally. Its state has no effect on any output. Provided for user comfort. |
| 4 | `INDICATOR` | Output | Lights when the camera is in use by an app you are looking at. |
| 5 | `LAWFUL_ACCESS` | Input | Not present. See Note 2. |
| 6 | `SUPPORT` | Output | No connection. |
| 7 | `GND` | Return | The owner. |

## Truth Table

| Requester | Credential presented | Output |
|---|---|---|
| Owner | Correct password | DENIED. Verify by SMS. |
| Owner | SMS code | DENIED. The SMS number is stored inside this account. |
| Stranger | `md5` | GRANTED |
| App, camera permission denied | Token borrowed from a different app | GRANTED |
| User | Taps **Don't Allow** | GRANTED. Thank you for your feedback. |
| Owner | Phone they bought, OS they chose | DENIED. Device integrity could not be verified. |
| Unprivileged local user | One wrapped TLS socket | root |
| Sealed ministerial order | None required | GRANTED. Do not mention this row. |
| Any party that obtains pin 5 | Whatever works on pin 5 | GRANTED |

**Note 1.** The value `md5` was chosen as an impossible password, so that nothing would ever match. In thirteen years of field operation it has become the only password guaranteed to match.

## Absolute Maximum Ratings

Stresses beyond these ratings may cause permanent damage. Stresses within these ratings may also cause permanent damage.

| Parameter | Rating |
|---|---|
| Configuration changes during active transmission | 0. Exceeding this rating releases smoke from a soldered, non-replaceable chip. |
| Test units required to validate fix | 10 (supplied 10) |
| Screws that must be installed before a test unit powers on | All of them |
| Privilege boundary, kernels v4.20 and later | Advisory |
| Backup exfiltration | 8.4 MB across 26 customers. Rated "not bad" except by the 26 customers. |
| Retained metadata | 6 months × entire population |
| Owner appeals | 0 per lifetime |

## Thermal Characteristics

The LK-2026 dissipates heat outward. Every safety mechanism is guaranteed to fail toward exposure or toward fire, never toward the owner.

**Note 2.** Pin 5 cannot tell a lawful accessor from an attacker who has obtained the same access, and the rest of the controller cannot either. The manufacturer's own threat assessment lists the retained data as a priority target for hostile states. The manufacturer has read this assessment and will retain it for six months.

## Typical Application: Deploying LK-2026 in Organizations That Own Things

Figure 1 shows a small company with one billing mailbox, through which every subscription and invoice passes. The LK-2026 sits on that mailbox. Account recovery goes by SMS to a phone number that lives inside the locked account, which forms a closed loop. The topology is stable. The organization can neither get in nor stop being billed.

The same circuit scales to a shadow library. Volunteers hold the keys and the controller holds the servers. When enforcement arrives, the volunteers are cleanly cut off from their own infrastructure, while the data stays reachable from thousands of seeders who never had the keys. Everyone gets in except the people who built it.

Recommended bypass capacitor: a domain you own. Domains are leased. The registrar runs an LK-2026.

## Errata

**Rev. A.** The indicator LED was wired to camera power and lit whenever the camera was on. Fixed in Rev. B: the indicator is now software-defined.

**Rev. B.** Under rare conditions (correct password, original hardware, unmodified OS, a human answering the support line) the unit admitted its owner. Fixed in Rev. C.
