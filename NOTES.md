# Hackathon notes, 19 December 2026

"Hackathon for animals", San Francisco, 2 PM to 8 PM. These notes are a plain summary. They are not a transcript.

## What we built

- **Ally Finder:** paste a list of NY animal bills and get every current lawmaker ranked by four signals.
- **Receipt Checker:** check a claim about a lawmaker against the official records.
- **NY legislator dossiers:** one page for each of the 212 NY senators and assemblymembers.
- **CAFO-Watch map:** new factory farms seen from satellite imagery.
- **A second scorecard prototype** from another team: paste bills, poll the APIs, store the results in SQLite, and show member profiles. It overlaps the Ally Finder, so the two teams agreed to work together in fpi-lab.

## What Matthew asked for

Matthew Dominguez reviewed the Ally Finder and set the weights of the four signals:

| Signal | Weight |
|---|---|
| Sponsorship | 10 ("push it to the top") |
| Co-sponsorship | 7 |
| Committee vote | 6 |
| Floor vote | 3 |

He also asked for these:

- **Current lawmakers only.** The legislature changed after the elections. Some members left (for example, one went to the NYC City Council). The output must show only members who serve now.
- **New members.** About 51 lawmakers are new and have no state record. A later idea is to check the prior NYC City Council records of those who served there.
- **His bill list.** He has a list of the NY bills that he wants scored first. It must go into the database.
- **Money as a mark.** He wants PAC money from animal-industry companies to show next to a lawmaker. Under the fpi-lab rules, money shows beside the record and never changes the score.
- **Two-person review.** He opened an issue asking that a second person agree to the scoring weights.

## Decisions

- **Rules.** All work follows the [fpi-lab rules](https://github.com/jamesmvh/fpi-lab/blob/main/RULES.md).
- **No private individuals.** An idea to match donors and voter files was not built. It is about private individuals, and the rules do not allow it.
- **New York first.** New York comes first, then other states. Federal data comes later for this track.
- **Floor speeches.** Floor speeches are a possible later signal.
- **Versioned data.** The database may move to Dolt ("Git for databases") so that data changes can be reviewed like code.
- **Avoid "thrashing".** Two people redesigned the same file and the last merge got all the conflicts. One project goes in one folder, with one owner at a time.
- **Look and feel.** The pages look like 1990s Craigslist: plain and fast.

## Other ideas heard

See "Ideas from the room" in [PROJECTS.md](PROJECTS.md).
