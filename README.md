# Yvonne's Lightning Strikes: public pick proof

Every box of picks on the Yvonne's Lightning Strikes customer app gets a **lock code**: a fingerprint of the picks.
This repository publishes the exact picks behind each code, so anyone can check them and see **when** they were published.

## How to check a code
1. Open the pick file (for example `2026/week11/official.json`).
2. Compute its SHA-256 and take the first 16 characters, upper case. On a Mac or Linux: `shasum -a 256 official.json | cut -c1-16 | tr a-f A-F`
3. That text must equal the code shown on the customer app and in the table below.
4. The time each file was added is the **commit time shown here on GitHub**. It is recorded by GitHub, not by the app.

## Week 11 (Sunday Nov 22, 2026)
| Box | File | Lock code | First live on the app (from the private log) |
|---|---|---|---|
| Official picks (Golden, Hot, moneylines, spreads, totals, scorers, parlay cards) | `2026/week11/official.json` | **B5FDB11D3E781E83** | 11:03 AM ET (earlier version; two legs changed before kickoff, see below) |
| Cross Sports (NBA picks) | `2026/week11/cross.json` | **8C67F9B73A902B62** | 11:09 AM ET |
| Genie in a Bottle Picks (slip as placed 12:58 PM) | `2026/week11/genie.json` | **BAA050C615568061** | 1:11 PM ET (after the 1:00 games started) |
| Sunday Night Picks | `2026/week11/late.json` | **6CAD0AA8102E3D61** | 4:34 PM ET (before the 6:00 PM NBA and 8:20 PM NFL games) |
| Monday Picks | `2026/week11/monday.json` | **75DCDBC80C2CF9A7** | Mon Nov 23, 7:14 PM ET (before the 8:15 PM NFL kickoff. Any NBA game that tipped at 7:00 PM ET was already underway) |

## Week 12 (Thanksgiving week, Nov 26 to Nov 29, 2026)
| Box | File | Lock code | Posted |
|---|---|---|---|
| Official picks, Week 12 (Golden HOU ML, Hot JAX ML, engine picks only) | `2026/week12/official.json` | **512C1B3E46B433FF** | Sun Nov 29, 11:40 AM ET, before the first game (1:00 PM ET). Released by hand; the scheduled 11:30 release had not posted yet |
| Yvonne's Genie Max (12-leg slip, $20 to pay $45,212.66) | `2026/week12/genie_max.json` | **BF09F17FFEAEDF75** | Sun Nov 22, about 8:40 PM ET, before the first game (Thu Nov 26, 1:00 PM ET) |
| Yvonne's Genie Max, Week 12 Sunday (13 legs, $5 to pay $11,475.64) | `2026/week12/sunday_genie_max/genie_max.json` | **8F9F401FCC9D03A6** | Sun Nov 29, about 10:40 AM ET, before the first game (1:00 PM ET) |

The first bet was placed on DraftKings Sun Nov 22 at 7:53:46 PM ET. The Sunday slip (ticket DK639315604391253836) was placed Sun Nov 29 at 9:47:19 AM ET; its three screenshots are in `2026/week12/sunday_genie_max/`. The three slip screenshots (`dk_slip_*.png`) and the published picture (`genie_max_post.png`) are in the same folder. The code proves the 12 legs were fixed when this file was added, as timed by GitHub. The screenshots show the placement time. Both are display-only and not in the Lightning Strikes record.

## Week 13 (Dec 5 to Dec 7, 2026)

| What | File | Lock code | Posted |
|---|---|---|---|
| Yvonne's Genie 18 (9 games, a win pick and a total in each; no prices) | `2026/week13/genie18/genie18.json` | **76FF54259BD63327** | Sat Dec 5, 1:10 PM ET, before the first game (Texas–Georgia, 4:00 PM ET) |
| Double-Up, Week 1 ($100: Eagles ML + Commanders ML) | `2026/week13/tickets/2026_week13_1_doubleup.json` | **0E0344BEDE99FFCB** | Sat Dec 5, 7:12 PM ET, before the first game (Sun 1:00 PM ET) |
| 10K Challenge, Life #2, Step 1 ($50: Bears ML + Bills ML) | `2026/week13/tickets/2026_week13_2_10k_life2_step1.json` | **979BB79373A1B113** | Sat Dec 5, 7:12 PM ET, before the first game (Sun 1:00 PM ET) |

## Honest notes
- **This repository was created on Nov 22, 2026 at about 5 PM ET.** The Week 11 files below were added after the 1:00 PM games started, so for Week 11 the *independent* timestamp covers only what was added at that moment. The "first live" times in the table come from the app's own private history and cannot be checked from here.
- **Official picks changed before kickoff.** The 11:03 AM version had Max Return legs KC -10 and NO@CHI Under 58.5. They became KC -6.5 and Under 60.5 (to match lines sportsbooks offer). The Cross Sports box also lost a "Tier A" label on Celtics ML after the noon recheck. The code here is the version published at about 5 PM.
- **Genie in a Bottle Picks** was posted at 1:11 PM, after the 1:00 games started. It is not counted in the record.
- **From Week 12 on,** the codes and pick files are added here at the moment the picks are posted, before kickoff.
- Research picks, not guarantees. 21+. 1-800-GAMBLER.
