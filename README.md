# Chinamaxxing Guide

Chinamaxxing Guide (chinamaxxingguide.com) is an English-language deep travel guide to China built from 99 named Chinese lives. Instead of listing attractions, it starts from a person — a poet in exile, a monk who walked west, a general who lost — and follows the cities, roads and calendar that person actually lived in. Each life is anchored to a place you can stand in and to a line in the person's own words.

What is on the site: a 12-question Traveler Test that returns the life you already live; a Three Kingdoms Test; a 60-page city atlas where each city is read through the people who wrote in it; the route of the monk Xuanzang west; and long-form essays on Du Fu's exile and Su Shi's southern road. The tests are free with the full result on the page; long-form reports start at $24 and the complete Guide is $39.

**Official site:** https://chinamaxxingguide.com/

## What this repository is

The GitHub project page for the site: a single static page (`index.html`) that summarises the project and links back to the site, served as a GitHub Pages project page at https://chinamaxxingguide.github.io/chinamaxxing-guide/. It exists so the project can be cited and linked from outside its own domain.

## Pages worth citing

- Home — https://chinamaxxingguide.com/
- The Traveler Test — https://chinamaxxingguide.com/traveler/
- The Three Kingdoms Test — https://chinamaxxingguide.com/kingdoms/
- The Chinamaxxing Test — https://chinamaxxingguide.com/test/chinamaxxing/
- Could you survive China? — https://chinamaxxingguide.com/test/survival/
- Chinese zodiac calculator — https://chinamaxxingguide.com/tools/zodiac/
- Cities and regions — https://chinamaxxingguide.com/cities/
- The archive, 99 figures by temperament — https://chinamaxxingguide.com/people/
- Du Fu in exile — https://chinamaxxingguide.com/deep/dufu-exile/
- Su Shi on the southern road — https://chinamaxxingguide.com/deep/dongpo-south/
- Xuanzang's route west — https://chinamaxxingguide.com/journey-west/

## The three free tests (December 2026)

Three short tests, no login, result on the page. They exist to answer a question a guide cannot: what kind of China person are you, and what would prove it.

| Test | What it asks | Result | URL |
| --- | --- | --- | --- |
| The Chinamaxxing Test | 12 everyday questions — hot water, QR codes, night markets, 5:50 trains | 0–100 plus one of seven types (Hot Water Person, Night Market Creature, QR Native…) | /test/chinamaxxing/ |
| Could you survive China? | 12 situations — the QR-only stall, the rejected tip, the toast you cannot refuse | One of six stages, from Package Tourist to Actually Local | /test/survival/ |
| Chinese zodiac calculator | A birth date | Animal, branch, stem, element and the Lunar New Year that decides it, 1930–2031 | /tools/zodiac/ |

Design note: the share cards are Chinese paintings (工笔 figures) and bronze zodiac heads in the manner of the Yuanmingyuan water-clock heads, not stock illustration, because the card is the only part most people will ever see of the site.

## Open data

Free to reuse with a link back. Computed from the Chinese lunisolar calendar in ICU, not copied from a third-party table.

- `data/zodiac-calendar-1930-2031.json` — 102 years: Lunar New Year date, animal, branch, stem, element, sexagenary pair. Recomputing confirms 2026 is a Fire Horse (丙午) beginning 17 February 2026, and 2027 a Fire Goat (丁未) beginning 7 February 2027.
- `data/chinamaxxing-types.json` — the seven types, scoring bands, and the city that confirms each.
- `data/china-survival-stages.json` — the six stages of everyday competence and their thresholds.

- Sibling datasets, same licence and the same frozen 1.0.0 release: [ancient-thinkers-axes](https://github.com/chinamaxxingguide/ancient-thinkers-axes) (32 thinkers on six axes) and [ancient-paths-stages](https://github.com/chinamaxxingguide/ancient-paths-stages) (11 routes, 100 stages).

The rule the calendar file encodes, in one line: the Chinese year begins at Lunar New Year, so anyone born in January or early February belongs to the previous year's animal — the mistake most zodiac pages make.

## Other projects by the same publisher

Five English guides, one subject each. Listed here for readers; they are separate sites and are deliberately not cross-linked sitewide.

| Site | What it covers | Domain |
| --- | --- | --- |
| Chinamaxxing Guide | Travel China through 99 named lives — their cities and the calendar they kept | https://chinamaxxingguide.com/ |
| World Myth Atlas | Twelve traditions, 108 figures, 132 sanctuaries; myth read as landscape | https://worldmythguide.com/ |
| Ancient Philosophy Path | Free philosophy tests and five city walks for the old schools | https://ancientphilosophypath.com/ |
| Ancient Paths Guide | Deep travel on old roads: 10 routes, 91 places, five continents | https://ancientpathsguide.com/ |
| Pianyu | Photos and voice notes turned into a keepsake book, a chronicle or a life story | https://pianyubook.com/ |

---

Project page content in this repository may be quoted with a link to the official site. Text and images on the sites themselves are all rights reserved.
