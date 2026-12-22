# VTDC Authors Atlas

**Open the atlas: https://atlas-science.github.io/VTDC_atlas/**

A map of the people of **VTDC, the International Workshop on Virtualization Technologies in Distributed Computing**: a workshop on virtual machines and other virtualization in grids, clusters and clouds.

- Every circle is a person who wrote a paper or gave a talk at VTDC.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's VTDC papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

VTDC has its own organizers and programme committee, but it always met together with a bigger
conference (its *host*). It began in 2006 at SC in Tampa, met at SC again in 2007, at ICAC in 2009, and then with HPDC (2010-2013 and 2015).

| Host | Conference | Years |
|---|---|---|
| SC | The International Conference for High Performance Computing, Networking, Storage and Analysis | 2006-2007 |
| ICAC | The International Conference on Autonomic Computing | 2009 |
| HPDC | The ACM International Symposium on High-Performance Parallel and Distributed Computing | 2010-2013, 2015 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the VTDC galaxy
lies partly inside each host galaxy that is already in the joint atlas, as much as its share of the editions
held there.

## What is inside

The papers of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the current
build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp (the dblp XML dump), from the ACM and IEEE records in Crossref for the books
  that dblp does not list, and from the SC programme pages (https://sc22.supercomputing.org/ and later years).
- **Talks**: keynotes, invited talks and panels are shown with a label and counted apart from the papers.
  A one- or two-page text by one author in the proceedings is a keynote (when it opens the book) or an
  invited talk.
- **Not complete yet**: the sessions and session chairs of all years, and the keynotes of 2006-2010.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
