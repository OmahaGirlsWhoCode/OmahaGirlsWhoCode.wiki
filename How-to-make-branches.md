You should make a new branch if you are changing code.  You should stay on the branch as long as it takes to update the code feature.  You should name your branch with dashes between words (no spaces).

e.g. `updates-to-contact-info`

To make a branch, go to the home page of your repo.  Click the branch button, and type in a new branch name.  A new branch will be created.

<img src="assets/branches-gui.png">

It is very important that you always check the branch before committing a change.  The default branch is either `gh-pages` or `master`.  So you will need to change it every time you go back to your repository root.

Anytime you wonder if you are on the right branch, you can look at your url.  The url is:

  github.com + GitHubUserName + RepositoryName + some-github-meta-tag + currentBranch + fileName (if applicable)

In the url `https://github.com/OmahaGirlsWhoCode/TechAroundO/tree/master`, the branch is `master`.  In the url `https://github.com/OmahaGirlsWhoCode/TechAroundO/blob/gh-pages/game.html`, the branch is `gh-pages`.


In this repository, the `gh-pages` and `master` branch are protected so that only an instructor can make changes to them.  This is because the site is live, and we want to protect the code.  However, that may not be true of other repositories you work on.  

Know what branch you're on before you commit!
