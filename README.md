<p align="center"><img src="docs/images/hero.png" alt="fpi builders: tools that help New York animal advocates find their allies, from public records" width="100%"></p>

<div align="center">

# fpi-builders

**Open tools that help New York animal-policy advocates find allies in the State Legislature, from public records.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)

[Projects](PROJECTS.md) · [Start here](CONTRIBUTING.md) · [Rules](#rules) · [Hackathon notes](NOTES.md)

</div>

The first user is Matthew Dominguez, an animal-policy lobbyist at FPI. He needs to know which NY lawmakers will sponsor, co-sponsor and vote for animal bills. You do not need to be a programmer to help.

## What you can build

- **[Bill tagging and record review](PROJECTS.md#1-ny-bill-tagger).** Check bills and records by hand so that they can count in the scores.
- **[Albany digest and meeting packets](PROJECTS.md#3-session-tracker-and-weekly-albany-digest).** Give Matthew a weekly summary and one page per lawmaker.
- **[New data sources](PROJECTS.md#6-next-state-pipeline).** Add floor speeches, Senate votes, new members and other states.
- **[Public-records maps](PROJECTS.md#7-corporate-campaign-public-records-maps).** Map the records about a company or a new factory farm.

[PROJECTS.md](PROJECTS.md) has all ten projects, with skills needed and done-when.

## Quick start

1. Ask the owner (ptlnextdoor) to add you as a collaborator.
2. Clone the repository: `gh repo clone ptlnextdoor/fpi-builders`.
3. Pick a project in [PROJECTS.md](PROJECTS.md).
4. Open an issue with the "Project" form.
5. Make a branch, work in `projects/<name>/`, and open a pull request.

[CONTRIBUTING.md](CONTRIBUTING.md) explains each step, and how to let Claude Code or Gemini run git for you.

## How fpi-lab was built

<p><img src="docs/images/built.png" alt="Merged pull requests on fpi-lab by author: Aayushya Patel 116, Yash Patel 34, Jerry Xiao 29, Matthew Dominguez 22, James Morgan 16. Measured 2026-12-20 04:29 UTC." width="100%"></p>

[fpi-lab](https://github.com/jamesmvh/fpi-lab) is the data engine under these projects. James Morgan made the repository and wrote its rules and roadmap. Jerry Xiao (i098) built the scorecard engine and its dashboard. Yash Patel (PatelTheKanu) built the NY bill data, the tagging log and the Dolt database. Matthew Dominguez gave the bill list and the scoring weights. Aayushya Patel (ptlnextdoor) built the public-records data layer and the tools on top of it.

### Merged pull requests, measured 2026-12-20 04:29 UTC

| Contributor | Merged PRs | Share | Main areas |
|---|---:|---:|---|
| Aayushya Patel (ptlnextdoor) | 116 | 53.5% | NY votes and Ally Finder, NY and federal lobbying, PAC money, SEC and USDA records, Federal Register, dossiers, briefings, data checks |
| Yash Patel (PatelTheKanu) | 34 | 15.7% | Rating method and weights, two-person tagging logs, NY bill tracker, bill pages, Dolt database |
| Jerry Xiao (i098) | 29 | 13.4% | Scorecard CLI and dashboard, NY fetcher and bill classifier, scoring rules, CI |
| Matthew Dominguez (matthewtdominguez-ops) | 22 | 10.1% | FPI's NY bill list, site pages and copy, newcomer docs, roll-call source notes |
| James Morgan (jamesmvh) | 16 | 7.4% | Query server, research on how animal laws pass, rules, site, NY bill search |
| Total | 217 | | |

Source: `gh pr list -R jamesmvh/fpi-lab --state merged`, counted by PR author. Commits pushed to main without a PR are not counted. Closed issues by assignee: ptlnextdoor 34, PatelTheKanu 24, matthewtdominguez-ops 20, jamesmvh 7, i098 4.

<details>
<summary>The 116 ptlnextdoor PRs, by area</summary>

| Area | PRs |
|---|---:|
| NY votes and Ally Finder | 27 |
| NY lobbying and money | 17 |
| Federal lobbying (LDA) | 14 |
| Federal members, organisation lists, House disclosures, relationships, Dolt sync | 14 |
| Site and UI | 9 |
| Briefings and hearing view | 8 |
| Data checks and fetch log | 8 |
| USDA boards | 5 |
| Federal Register and comments | 5 |
| SEC corporate ties | 4 |
| Legislator dossiers | 3 |
| FEC PAC money | 2 |

</details>

### What the data layer covers

Counts from the data files on fpi-lab main, 2026-12-20. The farm count comes from the CAFO-Watch map data, which the dossiers read.

- 11,771 NY sponsor, co-sponsor, committee and floor vote records.
- 1,222 NY lobbying filings and 315 federal LD-2 lobbying filings.
- 4,469 PAC contributions to members of Congress, from FEC bulk files.
- 15 SEC-listed animal agriculture companies, with 1,194 listed subsidiaries.
- 87 checkoff board members and 198 USDA advisory committee seats.
- 212 NY legislator dossiers, plus 51 short pages for members-elect.
- 1,200 permitted NY factory farms mapped to their districts.

## Rules

Every project follows the rules of fpi-lab, the main data engine:

1. Use official public records only, and link each fact to its record.
2. Never match a person to a record on a name alone.
3. "Unknown" is not "absent". A missing record is not a "no" vote.
4. Show money beside the record. Never say that money caused a vote.
5. Politics only. No private life, and no private individuals.

## Live demos

These are temporary public demo links. They may change.

- [Hub](https://ensures-oasis-twenty-where.trycloudflare.com/site/index.html): one page with links to every demo.
- [Ally Finder](https://ensures-oasis-twenty-where.trycloudflare.com/site/allies.html): rank current NY lawmakers by their record on a list of bills.
- [Receipt Checker](https://ensures-oasis-twenty-where.trycloudflare.com/site/receipt.html): check a claim about a lawmaker against the records.
- [NY legislator dossiers](https://ensures-oasis-twenty-where.trycloudflare.com/site/ny/members/index.html): one page for each of the 212 lawmakers.
- [CAFO-Watch map](https://urls-photographs-long-moderators.trycloudflare.com/): new factory farms seen from satellite imagery.

## Repository layout

- [`projects/`](projects/): one folder for each project. Copy [`_template/`](projects/_template/) to start.
- [`docs/`](docs/): images.
- [`.github/`](.github/): issue and pull request templates.
- [`NOTES.md`](NOTES.md) and [`PEOPLE.md`](PEOPLE.md): the 19 December 2026 hackathon and who was there.

## License

[MIT](LICENSE). You can use and change this code if you keep the license notice.
