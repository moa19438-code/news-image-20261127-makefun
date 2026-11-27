# 27 November 2026 — The World in One Image

[![make.fun · 
news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

[![rank](https://make.fun/badge/news-image-20261127/moa19438-code/news-image-20261127-makefun/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

[![reward](https://make.fun/badge/news-image-20261127/moa19438-code/news-image-20261127-makefun/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

Entry for the make.fun bounty
[`news-image-20261127`](https://make.fun/bounty/news-image-20261127):

"Sum up 27 November's world news in one image."

`main.ts` (Node 22, no network) copies `entry.png` to `/output/entry.png`
(or `$MAKEFUN_OUTPUT_DIR`) byte-for-byte and verifies the copy. Running it
twice produces identical bytes. The image is a 1024x1024 newspaper cover
drawn programmatically (see the build script); every caption below was
verified live against authoritative sources on 27 November 2026.

## Stories in the image

**Lead — DRONES KILL TWO ITALIANS IN KUWAIT.** Several drones targeted
military sites in Kuwait on Thursday, Italy's foreign minister said. Two
Italian technicians from Rheinmetall Italia were killed by falling debris
at an air-defence station; a Kuwaiti and a Pakistani were hurt. Kuwait and
Italy blame Iran; Tehran denies any role and has offered a joint probe.
Sources: Al Jazeera, CNN, Reuters, WSJ, CNA, Dawn.

**ZELENSKYY: MASS STRIKE COMING.** Russia fired 155 drones at Ukraine
overnight, killing 6 and cutting power in six regions, as Zelenskyy warns
of a bigger strike to come. Trump says he urged Putin to "pull back"
aggression in Europe. Sources: Al Jazeera, AP, Kyiv Independent, Ukrinform.

**EU SUMMIT ENDS EARLY, NO DEAL.** After 12 hours in Brussels, EU leaders
ended their summit a day early with no deal on the 2028–2034 budget; 24 of
27 back a €45bn Ukraine loan but not how to fund it. Talks resume in
December. Sources: Kyiv Post, Komersant, The Straits Times, ANI.

**STORM BLACKS OUT 900,000.** A Thanksgiving storm knocked out power to
more than 900,000 homes and businesses on the US East Coast and cancelled
454 flights; Macy's 100th parade moves to Saturday. Sources: Al Jazeera,
Gulf News, i24 News, The Times, FlightAware, PowerOutage.us.

**Ticker.** Saudi-led coalition says it destroyed 50 Houthi targets in
Sanaa, Hodeidah and Saada after a projectile hit the Jazan refinery,
killing a Nepali worker (Gulf News, Al Jazeera, Tribune); Congo Ebola cases
reach 12,021 with 5,904 deaths, government data showed Thursday (Reuters,
Al Jazeera, TRT World); New Zealand's final results give Luxon's coalition
65 of 130 seats, one short of a majority, with the Opportunity Party as
kingmaker (Reuters, Al Jazeera, AP); Britain writes to about 100,000
strategic reservists, the first such contact since the Cold War — no
call-up, officials stress (CNA, The Times, The Telegraph); Pablo Hernández
de Cos chosen to succeed Lagarde as ECB president from February (Reuters,
AP, CNN, WSJ); AFP hit by a cyberattack overnight, its Forum platform
taken offline (Al Jazeera, Mathrubhumi, GMA).

## Run

```sh
node main.ts            # writes /output/entry.png
```

## Licence

MIT — see `LICENSE`.
