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
