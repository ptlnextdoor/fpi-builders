# Projects

Pick one, open an issue with the "Project" form, and put the work in `projects/<name>/`. Skills:

- **Non-coder:** you read records and make decisions. A browser and care are enough.
- **Some code:** you can run a script, or ask Claude Code or Gemini to write and run one.
- **Coder:** you can write and test a small program.

Every project follows the [fpi-lab rules](https://github.com/jamesmvh/fpi-lab/blob/main/RULES.md).

## 1. NY bill tagger

- **Why Matthew needs it:** Matthew gave a list of 228 NY bills that he wants scored. A bill counts in the scores only after two people agree on its tag (pro-animal, anti-animal or mixed). Right now most bills have one tag or none.
- **What to build:** a simple review flow. Each reviewer reads the bill text on nysenate.gov and records a tag, their name, the date and one line of reason. Use `./fpi tag` in fpi-lab, or a shared sheet that a script imports.
- **Skills:** non-coder (tagging), some code (the import).
- **Done when:** all 228 bills have two matching tags, or are marked "disputed" with both reasons.

## 2. Record reviewer

- **Why Matthew needs it:** the engine does not guess. Records that it cannot match with certainty go to a review queue, and they stay out of the scores until a person decides.
- **What to build:** work through the queues and record each decision with a source link:
  - 15 NY roll-call names that fit two lawmakers (`./fpi unmatched`). Settle them from committee rosters.
  - 132 NY PAC contributions. Check that each PAC is the registered PAC of the organisation, not a name match.
  - A sample of federal LD-203 contribution reports. Check that the filer and the recipient are matched correctly.
- **Skills:** non-coder.
- **Done when:** each queue is empty, and each decision has a name, a date and a link.

## 3. Session tracker and weekly Albany digest

- **Why Matthew needs it:** he must know each week which animal bills moved, which committees meet, and who voted.
- **What to build:** a script that runs once a week, reads the NY Senate Open Legislation API and the Assembly site, and writes a one-page digest: new animal bills, bills that moved, upcoming committee agendas, and new votes.
- **Skills:** coder.
- **Done when:** the digest runs on a schedule for two weeks, and each line links to its official record.

## 4. NY meeting-prep packets

- **Why Matthew needs it:** before he meets a lawmaker, he needs one page about that person.
- **What to build:** a generator that takes a lawmaker's name and makes a printable page from the dossier data: district, committees, animal-bill record, "why" line, and the official office contact.
- **Skills:** some code.
- **Done when:** Matthew can make a packet for any current lawmaker in under one minute, and every fact on it has a link.

## 5. Floor-speech transcriber

- **Why Matthew needs it:** what a lawmaker says in a floor debate is a signal that votes do not show.
- **What to build:** download the Assembly and Senate debate videos for animal bills, transcribe them with Whisper, and mark the time where each lawmaker speaks on the bill.
- **Skills:** coder.
- **Done when:** the transcripts for 10 animal-bill debates are searchable by lawmaker and by bill, with a link to the video time.

## 6. Next-state pipeline

- **Why Matthew needs it:** New York is first, but the same process applies in every state. Only the data source changes.
- **What to build:** an adapter that loads one more state (pick one) from Open States into the same tables that fpi-lab uses for NY: bills, sponsors, committee votes and floor votes.
- **Skills:** coder.
- **Done when:** the scorecard runs for the new state with a small bill list, and the tests use made-up data.

## 7. Corporate-campaign public-records maps

- **Why Matthew needs it:** campaigns put pressure on what companies care about: permits, zoning, insurance, inspections and local opposition. A map of public records shows where that pressure can go.
- **What to build:** for one company, a table of every public-record source (inspections, permits, labour, environment, courts, lobbying) with the hit count, the cost, and whether it can be scripted. The Calgary Co-op map is the model to copy.
- **Skills:** non-coder (search), some code (fetch scripts).
- **Done when:** the map covers the company and its facilities only, each count has a date, and staff names are left out.

## 8. Members-elect and their prior NYC City Council records

- **Why Matthew needs it:** about 51 NY lawmakers are new after the elections and have no state record. Some of them served on the NYC City Council before.
- **What to build:** list the members-elect from official sources, find the ones with City Council service, and load their Council sponsorships and votes on animal bills from the Council's Legistar records.
- **Skills:** some code.
- **Done when:** each new lawmaker has a row: "prior Council record" with links, or "no prior record found".

## 9. NY Senate votes

- **Why Matthew needs it:** Senate committee and floor votes are a large part of the score.
- **What to build:** when an Open Legislation API key is available, fetch the Senate votes for the tagged bills and load them as dated actions with source links.
- **Skills:** coder.
- **Done when:** Senate votes for all tagged bills are in the database. Voice votes are marked unknown, not counted.

## 10. CAFO-Watch world model labels

- **Why Matthew needs it:** a map of where factory farms are being built helps campaigns act before a farm opens.
- **What to build:** label barns and farm sites from OpenStreetMap and open building footprints, then check a sample by hand against satellite imagery. Feed the labels to [cafo-watch](https://github.com/ptlnextdoor/cafo-watch).
- **Skills:** non-coder (hand checks), some code (OSM and footprint queries).
- **Done when:** a labeled set with a recorded hand-check rate is in the cafo-watch repository.

## Ideas from the room

These came up at the hackathon. Nobody owns them yet. Open an issue if you want to start one.

- **Intervention studio:** compare possible interventions (policy, permits, investor pressure) by cost and effect before a group picks one.
- **Idea funnel:** a shared place where advocates drop ideas, and others vote and add evidence, so that good ideas get built.
- **Insurance and zoning risk maps:** show where a planned farm has flood, fire or zoning risk, because insurers and local boards respond to risk.
- **Cultivated meat and alternative protein:** track public policy and funding for alternative protein, in the US and in other countries.
- **Model evaluations for animal welfare:** test whether AI models push back when a user asks for advice that harms animals, for example overstocking animals in transport.
