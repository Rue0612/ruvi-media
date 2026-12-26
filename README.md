# ruvi-media

Screenshots, GIFs and videos shown in pull requests of
[ruvi](https://github.com/Rue0612/ruvi) and
[ruvi-harness](https://github.com/Rue0612/ruvi-harness), kept here so that
cloning the code does not download them.

## Adding files

1. Use the branch `images`. Put files in `<repository>/<topic>/`, one new topic
   folder per pull request, and never replace a file that is already linked.
2. Look at every file first: this repository is public. No real names, paths,
   e-mail addresses or tokens.
3. Commit, then push. If the push is rejected, run `git pull --rebase` and push
   again.
4. Link by commit, never by branch:

   `https://raw.githubusercontent.com/Rue0612/ruvi-media/<commit>/<repository>/<topic>/<file>`

Never delete the branch or rewrite its history: old pull requests would lose
their pictures.
