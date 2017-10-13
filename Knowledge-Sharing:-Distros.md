# Booking

## Perl
* No taint checking
* No threads
* No patches to perl that have not been sent upstream
* 5.18 - @INC backported, hash randomization, 
* site_customize.pl to remove . from @INC
* Compile with je-malloc (HUGE)
* RPM managed but painful (1300 CPAN RPMs)
    * System-RPM variant set more stable.
    * Puppet RPM tries to install RPMS one at a time.
    * 30 mins to build 1 RPM
* Pakket - multiple instances of RPMs
    * RPMS
* Moving to 5.24 now Then 5.26 later.
    * Plan to be 1 version behind.

________________________________
cPanel

cPanel
* started perl 5.6 dependency on B::C
* B::C working on 5.14 then stopped there for a while
* current version 5.22 and 5.24
* multiple Configure options...
* ship perl in a non default location: /usr/local/cpanel/3rdparty/perl/5XX/
* can install more than one version at the same time
* about ~50 patches: most of them sent upstream 
* 1060 cpan modules in a single git repo - custom yaml file + patches
* tool for updating from CPAN