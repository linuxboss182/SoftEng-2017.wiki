[This](https://github.com/agis-/git-style-guide) is a good guide.

### Core Working Guidelines
- _Always_ let the team know what you are working on.
- When you start working, make sure the branch you are working on is up to date.
- Commit frequently. A single commit should correspond to a single functional change.
- When you stop working or change branch, push your branch.
	- If you completed your changes and they work, push where you pulled from.
	- If it doesn't work, and it worked before, push to a new branch (`failing/[branchname]/[what-is-broken]`).
	- If you aren't done, push to `[branchname]/yourname`.
- Commits should be in the present imperative. ("Add feature", not "Added feature" or "Adds feature")
- A commit message summary (the first line) should be **no longer than 76 characters**.
	- There should be a blank line between the summary and details, if there are any.


### Commit Messages
- Limit commit summaries to no more than 76 characters.
- The commit summary should have a capitalized first letter, and no period at the end.
- Write commit messages in the imperative present tense (e.g. "add new feature").
	- "If this commit is accepted, it will [commit message]"
- Modify no more than **one** file per commit.
### Branches and Pushing
- Make a branch for each feature
- Push whenever you stop working or change branch
- Each branch should have a well-defined scope; if you want to edit other files, do so in another branch.
	- This includes very small edits, unless your branch's scope is "small edits to all files".

#### Branch names
- The base of a branch's name should be short and descriptive
- Use dashes to separate words
- Prefixes: use these common prefixes for the start of branch names
	- `dev/` for ongoing development
	- `test/` for test branches (and follow it with another prefix)
	- `feature/` for adding features to existing code (likely unnecessary until iteration 2)
	- `patch/` for minor changes
	- `failing/[prefix]` for broken sub-branches
- For bug fixes, use `bugfix/isNN/very-short-bug-description`, where NN is the issue number for the bug.
- When you have partially implemented a branch, append your name (`[branchname]/yourname`).

### Committing
- Never use `--force`; in the rare cases force is needed, use `--force-with-lease`.
	- If `--force` is _actually_ needed, we are having a crisis; leave it to Jesse.
- Limit commits to single changes.
	- For example, commit when you make the class skeleton, and again for each function.
	- If you made multiple changes in one file, you'll have to leave IntelliJ to commit them separately.
- **Commit often**
