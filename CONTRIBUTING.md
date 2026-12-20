# Contributing

Thank you for helping. Read the [fpi-lab rules](https://github.com/jamesmvh/fpi-lab/blob/main/RULES.md) first. You do not need to know git: an AI coding assistant can run every command for you.

## Before you start

1. Ask the owner (ptlnextdoor) to add you as a collaborator.
2. Install [GitHub CLI](https://cli.github.com/) and run `gh auth login`.
3. Install an assistant: [Claude Code](https://docs.claude.com/en/docs/claude-code) or [Gemini CLI](https://github.com/google-gemini/gemini-cli).

## The flow

1. **Clone.** `gh repo clone ptlnextdoor/fpi-builders`, then `cd fpi-builders`.
2. **Pick a project** in [PROJECTS.md](PROJECTS.md).
3. **Open an issue** with the "Project" form. Say what you will build and when it is done. This tells others not to start the same work.
4. **Make a branch.** `git switch -c <your-name>/<project-name>`.
5. **Copy the template.** `cp -r projects/_template projects/<project-name>`, then fill in its README.
6. **Commit often.** `git add projects/<project-name>` and `git commit -m "Add first bill tags"`.
7. **Push and open a pull request.** `git push -u origin HEAD`, then `gh pr create --fill`. Write "Closes #<issue number>" in the description.
8. **Merge.** When it works, merge it: `gh pr merge --merge --delete-branch`.

Do not push straight to `main`. A pull request keeps a record of each change.

## Let the assistant run git

Open Claude Code or Gemini in the `fpi-builders` folder and say what you want in plain words. For example:

- "Make a new branch called stella/bill-tagger and copy projects/_template to projects/bill-tagger."
- "Commit my changes with a short message and open a pull request that closes issue 4."
- "Pull the latest main and fix any merge conflicts in my project folder only."

Read what it plans to do before you say yes. Stop it if it wants to change files outside your project folder.

## House rules

- **One project, one folder.** All work for a project goes in `projects/<name>/`, with its own README. Do not edit another project's folder without asking its owner. This prevents two people redesigning the same file.
- **No secrets in git.** API keys go in environment variables or a local `.env` file that git ignores.
- **No private data.** No phone numbers, emails or home addresses of private people. Official office contacts of lawmakers are fine.
- **Link every fact** to the public record that it comes from, with the date you fetched it.
- **Large downloads stay out of git.** Commit the script that fetches them.

## Questions

Ask in the issue, or in the group chat.
