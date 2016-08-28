
A git branch allows you to work on code without it affecting your main branch.  Branches are used for specific features or specific coders.  

Every repository starts off with a master branch.  This repository is a github-pages hosted repository, so it already has two branches: gh-pages and master.  The `gh-pages` branch is the branch that is 'live' and showing on the website when you go to `https://TechAroundO.omahagirlswhocode.com`.  So you don't want to make changes to it.  You also don't want to make changes to the `master` branch as a rule.  You want to use the `master` branch as a last test before you change `gh-pages`.

You want to make your own branch.  

When you have tested your code and it works, and you feel it is ready, you can create a pull request.  A pull request is a way to have a conversation about a branch with other members of your team.  You can tag them in a pull request.  They can respond.  You can push more code onto your branch to address their suggestions or concerns.

When you are all done, you will merge your branch with master.  Once you merge your branch with master, your pull request is marked as `closed`.  You can still see your branch, but you will no longer code to your branch once the two branches are merged.

This is called version control, and it is a process by which code from different people is added to production, without (hopefully) breaking anything along the way