# Do We Need a Tertiary Test Suite?

Asking whether we need a tertiary test suite implies that we have primary
and secondary test suites.  What are they?

## What Are Our Primary and Secondary Test Suites?

- Primary

    The primary test suite is, of course, the test suite in the Perl 5 core
    distribution.

- Secondary

    The secondary test suite is the entirety of CPAN.  Until the past year there
    were probably only two people -- Andreas Koenig and Slaven Rezic -- who
    exercised this test suite.  They did so, and continue to do so, by filing
    Blead Breaks CPAN ("BBC") tickets when changes in blead broke existing CPAN
    distributions.

    In the past year many more of us had to begin to think of CPAN as Perl 5's
    secondary test suite.  To assess the impact of "no-dot-in-@INC", we had to
    devise ways of running blead against the entirety of CPAN, generally in a
    priority order determined by the "CPAN river."  (I discussed this in my
    TPC::NA talk in June ([How Do We Assess and Maintain the Health of the Perl 5
    Codebase?](http://thenceforward.net/perl/tpc/TPC-NA-2017/p5-codebase-health.pdf).)

## What Problems Remain Unaddressed by Our Primary and Secondary Test Suites?

Here I'll quote that TPC talk from June:

    Because of Perl's age and ubiquity many applications have been written in it.
    Some of those applications are widely found in open source software
    distributions and presume a stable "system perl" or "vendor perl" to run on.
    In the run-up to perl-5.26.0 we learned of cases where changes in blead would
    prevent well known utilities from running properly.

    One such case concerned F<autoconf> a GNU program to automatically detect the
    configuration settings of a given operating system.  F<autoconf> depends on
    Perl -- and other GNU programs in turn depend on F<autoconf>.  But
    F<autoconf>'s code had one instance of the Perl built-in C<do> function which
    was inconsistent with Perl 5.26's removal of 'C<.>' from C<@INC>.  Although
    the Perl maintainer on Gentoo Linux had reported that bug to F<autoconf>'s
    maintainers, those maintainers had not made a new release in a long time.

    L<http://lists.gnu.org/archive/html/bug-autoconf/2017-04/msg00002.html>

    F<autoconf> had also not been updated to reflect the fatalization of one
    warning in perl-5.26.0.  In order to prevent failures in F<autoconf> from
    cascading throughout the Linux world, the Perl 5 Porters -- very reluctantly
    -- had to make one small reversion in the source code relating to the removal
    of 'C<.>' from C<@INC>.

    L<https://rt.perl.org/Ticket/Display.html?id=130497#txn-1455865>

## What Would a Tertiary Test Suite Do?

A **tertiary** test suite would test against blead those applications which are:

- written in Perl; and
- widely distributed as packages in the major Linux and BSD distributions.

We would run this test suite periodically over the course of a year-long
development cycle, but particularly run it when we propose a deprecation or
subsequent fatalization of some Perl 5 functionality.  This test suite would
be used as the basis for dialog with the "Perl maintainers" of those
open-source distributions and guide our further actions.

## Do We Need It?

To be discussed.

## Would It Be Worth the Effort?

To be discussed.

## Bonus: how can we improve the primary and secondary test suite ?

To be discussed.

**_SUMMARY OF DISCUSSION_**

**ACTION ITEM:** Do we want/need a tertiary test suite?

**_RECOMMENDATION:_** A task force of four participants (Jim K, Eric H, Dominic H,
Niko T) has been formed which will develop a pilot program which will (a)
identify no more than five open-source programs in Debian Linux which are
dependent on Perl; and (b) run those programs' own test suites against monthly
development releases of Perl.