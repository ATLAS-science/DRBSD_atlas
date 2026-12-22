# DRBSD Authors Atlas

**Open the atlas: https://atlas-science.github.io/DRBSD_atlas/**

A map of the people of **DRBSD, the International Workshop on Data Analysis and Reduction for Big Scientific Data**: a workshop on making the huge data of scientific simulations and experiments smaller (compression, reduction) and analysing it.

- Every circle is a person who wrote a paper or gave a talk at DRBSD.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's DRBSD papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

DRBSD has its own organizers and programme committee, but it met together with bigger conferences
(its *hosts*). It began in 2017 with ISC in Frankfurt; in 2017 and 2018 it met twice a year, with ISC in June and with SC in November, and since 2019 it has met with SC only.

| Host | Conference | Years |
|---|---|---|
| ISC | The International Supercomputing Conference | 2017-2018 |
| SC | The International Conference for High Performance Computing, Networking, Storage and Analysis | 2017-2025 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the DRBSD galaxy
lies partly inside each host galaxy that is already in the joint atlas, as much as its share of the editions
held there.

## What is inside

The papers and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own: the workshop's own proceedings, or its
  part of a book shared with other workshops (found by the pages of the book's table of contents).
- **Talks** (keynotes, invited and lightning talks, panels) and some papers come from the programme pages of
  the workshop and of its host. They are shown with a label and counted apart from the papers.
- **Not complete yet**: the papers of ISC 2018 (DRBSD-3) and SC 2020 (DRBSD-6), the talks of several years, and the session chairs.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
