Here are a few recommendations to ensure commit messages in the public EGSnrc repository are consistent and compatible with a variety of git tools. For a more detailed explanation of why these things matter, read http://chris.beams.io/posts/git-commit/.

1. **Spell check** commit messages: they are public permanent (cannot be edited later)
2. Avoid private information, derogatory comments, etc., for the same reason
3. Limit the first line (title) of your commit message to 50 characters
4. Capitalize the title, and don't put a period `.` at the end of the line
5. Leave the second line blank, start body of commit if any on line 3
6. Favor an imperative mood (e.g., "Add new feature x" instead of "Added feature x")
7. Justify the body of the commit message to a width of 72 characters

#### Acknowledgements
 
When the commit follows from someone else's report, suggestion or comment (which was not submitted via a pull request), acknowledge the source in parenthesis at the end of the message, for example "(Error reported by John Smith)". Do not use the term "contributed by", which is reserved for people who modify files themselves.

#### Fix errors (immediately) with `git commit --amend` 
 
If you notice any problem in your latest commit, such as a typo or a file added by mistake, fix it immediately using `git commit --amend`. This only works for the most recent commit, and only until it is pushed upstream to the origin of your local branch.