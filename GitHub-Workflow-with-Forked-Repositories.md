Created a fork of the remote repository - so it is working on local computer in local fork

In order to be synced to original repo, we need to tell GitHub what is upstream from the local forked repo.
Commands:

git remote add upstream http://link-of-remote-origin-repository : **identifying the upstream remote origin**

git remote -v : this quickly verifies that origin is forked repo. and the upstream is original repo.

git fetch origin -v : fetching any changes made in LOCAL origin repo.

git fetch upstream -v : fetching any changes made in upstream repo. this stores upstream changes in an "upstream branch" on the fork

git merge upstream/master : merges fork with branch made from the fetched upstream changes

git push : pushed changes to local origin (forked repository)

See our GitHub tutorial: http://newtfire.org/dh/explainGitShell.html