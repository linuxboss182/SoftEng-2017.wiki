[This](https://github.com/agis-/git-style-guide) is a good guide.

### Commit Messages
- Limit commit summaries to no more than 76 characters.
- Write commit messages in the imperative present tense (e.g. "add new feature").
	- "If this commit is accepted, it will [commit message]"
### Branches and Pushing
- Make a branch for each feature
- Push whenever you stop working
#### Branch names
- The base of a branch's name should be short and descriptive
- Use dashes to separate words
- Prefixes: use these common prefixes for the start of branch names
	- `base/` for initial implementations
	- `test/` for test branches (and follow it with another prefix)
	- `feature/` for adding features to existing code (likely unnecessary until iteration 2)
	- `patch/` for minor changes
- For bug fixes, use `bugfix/isNN/very-short-bug-description`, where NN is the issue number for the bug.
- [_need some other name for reimplementations_]

### Committing
- Never use `--force`; in the rare cases force is needed, use `--force-with-lease`.
	- If `--force` is _actually_ needed, we are having a crisis; leave it to Jesse.
- Limit commits to single changes.
	- For example, commit when you make the class skeleton, and again for each function.
	- If you made multiple changes in one file, you'll have to leave IntelliJ to commit them separately.
- **Commit often**
