### Branches and Pushing
- Make a branch for each feature
- Push whenever you stop working
- Name branches in lowercase, with dashes separating words.
- Name feature branches "feature-[name]" (This is subject to change.)
#### Branch names

### Committing
- Never use `--force`; in the rare cases force is needed, use `--force-with-lease`.
	- If `--force` is _actually_ needed, we are having a crisis; leave it to Jesse.
- Limit commits to single changes.
	- For example, commit when you make the class skeleton, and again for each function.
	- If you made multiple changes in one file, you'll have to leave IntelliJ to commit them separately.
- **Commit often**


### Commit Messages
- Limit commit messages (the short ones) at no more than 76 characters.
- Write commit messages in the imperative (e.g. "add new feature").
	- "If this commit is accepted, it will ..."