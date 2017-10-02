# Distros

Technically we'll have Representatives from the following distros: Debian, cPanel, Booking. I'm not sure who else maintains a distro of sorts. ([Tux](/tux) does/did maintain HP-UX distro's [here](http://mirrors.develooper.com/hpux/downloads.html))

I [(Todd)](/toddr) for one would like to see a presentation then discussion about what patches these distros apply and why. Maybe also a explanation discussion of configuration options during build. My feel is that this might help porters with planning, etc. Agreed, I can talk about this from the Debian perspective --[Dom](/jmdhox) +1 from [Niko](/ntyni)

A review of bugs received by distros and how to manage them would be useful (eg Debian has nearly 200 open bugs on the perl package and it's not clear whether we are managing them in the most useful way).

# What Can We Do to Reduce Obstacles to the Use of Perl 5?

See separate page: [[What Can We Do to Reduce Obstacles to the Use of Perl 5?]]; proposed by [Jim Keenan](/jkeenan)

# Primer on Security and Value of Fuzzing

See separate page: [[Primer on Security and Value of Fuzzing]]; proposed by [Jim Keenan](/jkeenan)

# Need for t/porting/customised.t and improvements to sync-with-cpan

(proposed by [Dominic Hargreaves](/jmdh))

This is a frequent source of pain when maintaining perl packaging as it's an extra step whenever a dual-live module is touched. Can we eliminate the need to maintain `t/porting/customized.dat`? For Debian, all the information about deviations from upstream (= p5p in this context) is recorded by git. Why can't the same be true for p5p -> CPAN?

The description of this test says:

> customized.t checks that files listed in C<Maintainers.pl> that have been C<CUSTOMIZED>
> are not accidentally overwritten by CPAN module updates.

My understanding is that this is used by the `sync-with-cpan` tool which then uses it as a poor man's merge tool. However that tool also assumes we're running from a git checkout, so it would be a fairly straightforward task to rewrite this tool to use git for merging, which will hopefull make everyone's life easier (both Debian maintainers, and anyone running `sync-with-cpan`. Would this be a change others would feel happy with? Are there other uses for t/porting/customised.dat?

# Can Our Locales Handling Be Used in Perl 5 Advocacy?

See separate page: [[Can Our Locales Handling Be Used in Perl 5 Advocacy?]]; proposed by [Jim Keenan](/jkeenan)

# What Do We Want and Need from Smoke-Testing?

See separate page: [[What Do We Want and Need from Smoke-Testing?]]; proposed by [Jim Keenan](/jkeenan)

# Configure

See separate page: [the situation with Configure and metaconfig maintenance](https://github.com/p5h/2017/wiki/the-situation-with-Configure-and-metaconfig-maintenance); proposed by [Dominic Hargreaves](/dom)

See [[Configure]]

- Thread safety: _r funtions and detection

- cross-compiling

- open issues

- bus factor, available tuits

- what is our status regarding upstream dist

- make test pass (twice)
  after a make test, all passes and the commit(s) is/are pushed. Then the test fails on uconfig. What can we change to ease that situation

- fix g++ failures for not-longdouble builds:
```
     v5.27.3-30-g011c35bc25  Configuration (common) -Dcc=g++
     ----------- ---------------------------------------------------------
     F F F F F F 
     O O O O O O -Duse64bitall -Duselongdouble
     F F F F F F -Duseithreads
     O O O O O O -Duseithreads -Duse64bitall -Duselongdouble
```

# Devel::PPPort

proposed by [Karl Williamson](/khwilliamson)

# Do We Need a Tertiary Test Suite?

See separate page: [[Do We Need a Tertiary Test Suite?]]; proposed by [Jim Keenan](/jkeenan)

# Reproducible builds

proposed by [Niko Tyni](/ntyni)

The Perl build currently stores information about the build
environment, including at least the build time, the host name and
the kernel version. While some of these can be useful information
in bug reports, they hinder bit-by-bit reproducibility of the
build results between separate builds with the same toolchain (see
<https://reproducible-builds.org/> for some background.)

The things we have identified so far are

* perl.c uses __DATE__ and __TIME__ for the "Compiled at" information by default

* Config.pm / Config_heavy.pl store 'date' output as cf_time

* Config.pm / Config_heavy.pl store hostname and kernel information in myuname, myhostname and mydomainname

* Config.pm / Config_heavy.pl store user name and email address in cf_by, cf_email and perladmin

* LOCALTIME_{MIN,MAX} in config.h are affected by $ENV{TZ} (probably a bug?)

It might be useful to have a short discussion about whether all of these
are still considered important/useful, or if some of them could perhaps
be dropped.

[Tux](/tux): Maybe the approach in [Config::Perl::V](https://metacpan.org/release/Config-Perl-V) is helpful

The Debian perl packaging is currently overriding all of these to
hardcoded values during the build. While that's OK-ish for our purposes,
some of them could be easier to override. Documentation about this might
be useful for other distributions that might be interested in bit-by-bit
reproducibility,

Faking the kernel version seems somewhat cheap. Could/should we rather
replace it with something like "(n/a)", or is something expected to be
parsing the contents of $Config{myuname} ?

It would be nice if the build honoured the
[SOURCE_DATE_EPOCH](https://reproducible-builds.org/specs/source-date-epoch/)
environment variable, as this has quickly become a standard solution for
the build timestamps. Implementing this could be a concrete, if smallish,
actual hacking task.

(Here is a link to a discussion of reproducible builds within the BSD world:  [Christos Zoulas  on NetBSD fully reproducible builds](https://blog.netbsd.org/tnf/entry/netbsd_fully_reproducible_builds).)

# Short PVs

based on David Mitchell idea from commit ef06c870d41 / reworked as fd41e6e9dfd3

    add SHORT PVs

    This commit adds an option for storing small strings (<16 bytes on a
    64-bit system) directly in the XPV body of an SV.

    It's still work-in-progress. It passes all tests, but could probably
    benefit from optimisation work.

    It's not enabled by default: perl must be built with the new cpp define
    -DPERL_COPY_ON_WRITE3.

    As the name implies, this commit is the first part of what's intended to
    be a revamp of the COW implementation (COW1 was Nicholas's, COW2 was
    sprout's; this is COW3).

    The main things this commit does is:

    1) Adds an extra pointer-sized field to the XPV structure and all those SV
       types which inherit from it; so there's now (xpv_cur,xpv_len,extra)
       instead of just (xpv_cur,xpv_len) in every string-capable body type.

    2) Adds a new SV flag, SVf_SHORTPV, which indicates that the string is
       stored directly in the body.
    But code like

        sv = (... an SVt_SHPV SV...);
        s = SvPV(sv,len);
        SvUPGRADE(sv, SVt_PVMG); /* or SVt_PVIV etc */
        /* s is now invalid */

    is possibly too widespread to make this a viable scheme.