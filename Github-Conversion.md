# Introduction

We would like to move the primary repo where perl is maintained (https://perl5.git.perl.org) to github (something like https://github.com/p5p/perl5). 

# Advantages we hope to gain by this change:

* The visibility of Perl 5 increases.
    * More publicly accessible
* Continuous integration is possible.
    * For both the repo and forked branches.
    * Submitted pull requests.
* Code review is available integrated into the pull request.
* The repo is searchable and more easily indexed by search engines.
* Github comes with a ready made list of contributors which can submit patches without understanding the details of perlbug, git format-patch, etc.
* More transparency on who is a listed committer.
* Github projects 
    * Kahnbahn Boards - Who's working on what?
    * Tracks projects 
* Github maintains the infrastructure. We don't have to.
    * They are continuously enhancing the product in ways we'll be able to take advantage of down the road.

# Concerns raised and responses.

## How do we comment on the pull from the mailing list?

## We might have merges in the tree if we use github

## Merge styles and conventions

# Needed integration prior to switch.

# Future enhancements possible but not a blocker for switch

## Linter CI integration for pull requests

There are certain changes we know need an automatic response from us. Things like:

* Changing Configure.
    * We would want to give a canned response to PRs which change this.
* Altering anything in cpan/*
    * Normally we would want to suggest the contributor get with the CPAN author.
    * It is possible to automatically close the PR and re-open it in the CPAN author's github/RT when they submit a PR to p5p.

# Github issues

At this time, we do not recommend moving to github for issues. At a later date it might make sense but right now it over-complicates making the repo more accessible to contributors. 






https://travis-ci.org/p5h/perl5demo/
https://smoke.procura.nl/