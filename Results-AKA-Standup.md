# Intro

This page will allow you to quickly report on activities you did at the conference should you not have time to blog at the event.

## [Todd Rinaldo](/toddr)

Thursday October 12
* Discussed Conversion to github. Todd to write up proposal
* Talked with Dave Mitchell about Lazy Regexes
* Hack session about improvements to COW
* Stevan - MOP and discussions about how that'd be integrated into core.
    * Quite a bit of discussion about whether %HAS or @DOES should be allowed to be altered by mortals
    * This might be a good candidate to go into perlcritic as a don't touch var.
* Found out that XPV uses an offset so it doesn't have to allocate space for stash, magic
    * We can improve B::C with this knowledge
* 

## [Jim Keenan](/jkeenan)
- Made first commit to new metaconfig repository

## [Sawyer](/xsawyerx)
* Discussions: Github, MOP, goals/vision for Perl, smoke testing and blead, subroutine signatures, votes system, Unicode and safer utf8 layer, promoting more hackers on core, Linux distro testing, company-specific patches, security disclosure process, probably more.
* Helped review patches from cPanel and Debian
* Reviewed Perldoc on macOS issue

## [Lukas Mai](/mauke)

Thursday, 2017-10-12
- Discussion: moving the primary perl repo to github and using its pull requests
- Learned a lot about Configure / metaconfig;  
  Tux moved metaconfig primary repo to github;  
  discussed config changes to metaconfig build scripts
- Discussion: goals / vision for Perl
- Discussion: MOP

Friday, 2017-10-13
- Hacked on bin/mlint in metaconfig; partial rewrite in perl5
- Found bugs and submitted patches to upstream metaconfig
- Fixed (most) gcc 7 warnings in core perl, especially implicit fallthrough
- Disabled running t/porting/bench.t if a broken callgrind is detected

Saturday, 2017-10-14
- Cleaned up fallout from attempted gcc 7 warnings fix; found better solution (with dmq)
- Removed warnings from ext/SDBM_File and deleted an old unused file
- Discussion: smoke testing blead
- Discussion: subroutine signatures
- Discussion: cPanel/Debian core patches
- Reviewed parts of arc's "assume C89" branch
- Tried (fruitlessly) to track down the source of a spurious gcc `-Wclobber` warning for `S_fold_constants`

Sunday, 2017-10-15
- Read more mlint code
- Discussion: Debian core patches
- Discussion: maintenance, the votes system, clean history and perldelta
- Discussion: Unicode, UTF-8
- Submitted pull request for new metaconfig probe (for `__builtin_add_overflow`, etc)

## [Tux](/Ttux)
* Metaconfig
    * Moved metaconfig git repository to github
    * Created a new developer group for this github repository, reducing the bus factor from 2 to 6
    * Taught the team about metaconfig basics
    * Agreed on generalizing tool invocation and location
    * Update documentation
    * Try to lead/steer the new group :)
    * Finish memrchr integration
* Remove ccache from $Config{cc}
* Discussing on %Config
    * Remove ccache from Config::Perl::V's signature call
    * Agreed on removing ccache from $Config{cc} but keep the path of the compiler (if any)
* Release Config::Perl::V-0.29
* Many discussions
* HP-UX 11.11
    * Rebuilt kernel with a higher data segsize limit and restart smokes
    * Analyze smoke reports and new status after new kernel
* AIX
    * Clean up full disk
    * Restore remote access for Karl
    * Fix hints for g++ (thanks to [Karl](/khwilliamson) for spotting)
    * Fix hints for perl.exp
    * Fix smoke issue (with Karl)
    * Check Aaron's C89 changes

## [Nicolas R](/atoomic)

Thursday October 12
* github discussion
* ccache removal from Config, and potential interest of using it for our build
* Lazy Regexes idea
* exchange about merging COW from Yves and shortPV from Dave
* Stevan - MOP and discussions about how that'd be integrated into core.
* B::C attempt to cleat the extra _<* entries in main stash

Friday 13:
* can we have nice things talk
* investigate the id of using a cache for the hash of the hardcoded strings: prototype use gv_fetchpvs_hashed instead of gv_fetchpvs with enum...
* check impact of recent hash split strategy change ( fill ratio = 0.666 ) and split on conflict with cPanel source code
* swashnew / invlist 
* how to promote CORE hacking - challenge idea with pm groups ? - need to regroup with [Sawyer](/sawyer) on the topic
* distro 


Saturday 14:
* rebase cPanel patches on blead - https://github.com/p5h/perl5demo/pull/11
* signature discussion 

## [Niko Tyni](/ntyni) 

* metaconfig
  * discussions on moving the code to github with Tux et al.
  * several pull requests to the new github repository, mainly working on reducing the diff of probe units against dist upstream
  * included the metaconfig code in the Debian perl source package (version 5.26.1-1) and ensure that Configure regeneration works, resolving a longstanding 'missing source' issue - https://tracker.debian.org/news/879634

* perldoc and pagers: discussed the issue status and history with Sawyer, implemented a related (possibly temporary) fix in Debian for https://bugs.debian.org/870340

* participated in the "knowledge sharing / distros" discussion, giving a (moderately detailed) overview of the perl packaging in Debian

* presented the current status of Debian perl modifications, resulting in fruitful discussions on how to best fix them upstream so that the patches will not be necessary. Separate tickets will be filed based on this for detailed discussions. 

* discussed File-Path CVE-2017-6512 backported fixes with Jim Keenan to help with possible maint-* backports

* discussed "Downstream Testing of Blead" with Jim et al.

## [Dominic Hargreaves](/jmdh)

* Participated in discussion about the benefits of moving to github
* metaconfig
  * Learnt about how metaconfig is used and joined new maintenance team
  * Improved documentation and tooling to be more usable
  * Helped to clarify the update policy for Configure (updated Porting/pumpkin.pod and related documentation)
* Participated in distros knowledge sharing from the Debian perspective
* Proposed a facility for packagers to skip some tests that get in the way
  * this lets Debian drop three local patches
* Participated in review of Debian patches and recorded actions (to follow on wiki)
* discussed File-Path CVE-2017-6512 backported fixes with Jim Keenan to help with possible maint-* backports
* Advised on licensing considerations for new metaconfig units
* Participated in smoke testing and tertiary testing discussion (can Debian
  help with this?)
* Participated in security disclosure process discussion
* Worked on Configure related fixes in Debian with Niko (communication, patch review)
* Prepared and released perl 5.26.1 package for Debian