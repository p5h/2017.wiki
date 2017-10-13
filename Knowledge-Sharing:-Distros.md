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
* started perl 5.6 dependency on B::C
* B::C working on 5.14 then stopped there for a while
* current version 5.22 and 5.24
* multiple Configure options...
* ship perl in a non default location: /usr/local/cpanel/3rdparty/perl/5XX/
* can install more than one version at the same time
* about ~50 patches: most of them sent upstream 
* 1060 cpan modules in a single git repo - custom yaml file + patches
* tool for updating from CPAN

________________________________
Tux - HP-UX

pro

5.14.2
/pro
cc (HP C-ANSI-C)

unthreaded	64all
No old modules: -Dextra="none" -Dinc_verlion_list="none"

csh=tcsh

Add PROCURA modules
Add a shipload of "useful" modules (DBI, DBD*, CSV*, Tk, ...)

No test skipping, but (heavy) use of distroprefs (28 patches, 70 prefs)

------------------------------------------------------------------------
HP-UX

whenever I have time
http://mirrors.develooper.com/hpux/downloads.html

10.20: 5.22.1
11.00: 5.22.0
11.11: 5.24.0
11.23: 5.24.1
11.31: 5.24.1

/opt/perl32
/opt/perl64	64all longdouble

gcc

threaded
No old modules: -Dextra="none" -Dinc_verlion_list="none"

csh=tcsh

update *all* modules to current (including core)

Add a shipload of "useful" modules (DBI, DBD*, CSV*, Tk, ...)

32bit NO XML & SSL
64bit XML, SSL

No test skipping, but (heavy) use of distroprefs (28 patches, 70 prefs)