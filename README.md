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
