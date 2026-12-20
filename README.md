<p align="center"><img src="docs/images/hero.png" alt="fpi builders: tools that help New York animal advocates find their allies, from public records" width="100%"></p>

<div align="center">

# 🐔 fpi-builders

**Build small tools that help New York animal-policy advocates find allies in the State Legislature.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)

[Projects](PROJECTS.md) · [Start here](CONTRIBUTING.md) · [Rules](https://github.com/jamesmvh/fpi-lab/blob/main/RULES.md) · [Hackathon notes](NOTES.md)

</div>

This repository is a workshop for friends who want to build tools for animal-policy work in New York. The first user is Matthew Dominguez, a New York animal-policy lobbyist at FPI. He needs to know which state lawmakers will sponsor, co-sponsor and vote for animal bills, and which ones not to approach too early. The main data engine is [jamesmvh/fpi-lab](https://github.com/jamesmvh/fpi-lab). This repository holds the side projects around it. You do not need to be a programmer to help.

## Live demos

These run on a private Tailscale address for now. You can open them only from a device on the owner's tailnet. Ask in the group chat for access.

- **[Ally Finder](http://100.127.29.29:8741/site/allies.html).** Paste a list of animal bills and get every current NY lawmaker ranked by sponsorships, co-sponsorships, committee votes and floor votes.
- **[Receipt Checker](http://100.127.29.29:8741/site/receipt.html).** Paste a claim about a lawmaker and see the official records that support it or do not support it.
- **[NY legislator dossiers](http://100.127.29.29:8741/site/ny/members/index.html).** One page for each of the 212 NY senators and assemblymembers, with party, district, committees and recorded animal-bill actions.
- **[CAFO-Watch map](http://100.127.29.29:8732/web/).** A satellite map of new factory farms, from [ptlnextdoor/cafo-watch](https://github.com/ptlnextdoor/cafo-watch).

## Quick start

1. Ask the owner (ptlnextdoor) to add you as a collaborator.
2. Clone the repository: `gh repo clone ptlnextdoor/fpi-builders`.
3. Pick a project in [PROJECTS.md](PROJECTS.md). Each one says which skills it needs.
4. Open an issue with the "Project" form, so that others know you are on it.
5. Make a branch, do the work in `projects/<name>/`, and open a pull request.

[CONTRIBUTING.md](CONTRIBUTING.md) gives each step in detail. It also tells you how to ask Claude Code or Gemini to run git for you.

## The rules

Every project follows the [fpi-lab rules](https://github.com/jamesmvh/fpi-lab/blob/main/RULES.md). In short:

- Use official public records only, and link each fact to its record.
- Never match a person to a record on a name alone.
- "Unknown" is not "absent". A missing record is not a "no" vote.
- Show money beside the record. Never say that money caused a vote.
- Politics only. No private life, and no private individuals (no donor or voter lists of ordinary people).

## Repository layout

- [`projects/`](projects/): one folder for each project, each with its own README.
- [`projects/_template/`](projects/_template/): copy this folder to start a new project.
- [`PROJECTS.md`](PROJECTS.md): starter projects and ideas.
- [`NOTES.md`](NOTES.md): what happened at the 19 December 2026 hackathon.
- [`PEOPLE.md`](PEOPLE.md): who was in the room.
- [`.github/`](.github/): issue and pull request templates.

## License

[MIT](LICENSE). You can use, copy and change this code if you keep the license notice. Data that projects fetch keeps the license of its source.
