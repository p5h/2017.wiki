# Distros

Technically we'll have Representatives from the following distros: Debian, cPanel, Booking. I'm not sure who else maintains a distro of sorts.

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

- Thread safety: _r funtions and detection

- cross-compiling

- open issues

- bus factor, available tuits

- what is our status regarding upstream dist

# Do We Need a Tertiary Test Suite?

See separate page: [[Do We Need a Tertiary Test Suite?]]; proposed by [Jim Keenan](/jkeenan)

# Reproducible builds

(proposed by [Niko Tyni](/ntyni)

Perl currently embeds information about the build environment,
including at least the build time, the host name and the kernel
version. While some of these can be useful information in bug
reports, they hinder bit-by-bit reproducibility of the generated
binaries between separate builds with the same toolchain (see
[https://reproducible-builds.org/]reproducible-builds.org .)

The Debian perl packaging is currently overriding most of this embedded
information to hardcoded values. It might be useful to have a short
discussion about which of them are considered important and whether
some of them could perhaps be dropped altogether.

A concrete, if smallish, actual hacking task might be implementing
[https://reproducible-builds.org/specs/source-date-epoch/]SOURCE_DATE_EPOCH
support for cf_time.
