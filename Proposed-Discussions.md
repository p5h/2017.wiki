# Distros

Technically we'll have Representatives from the following distros: Debian, cPanel, Booking. I'm not sure who else maintains a distro of sorts.

I [(Todd)](/toddr) for one would like to see a presentation then discussion about what patches these distros apply and why. Maybe also a explanation discussion of configuration options during build. My feel is that this might help porters with planning, etc.

* [[What Can We Do to Reduce Obstacles to the Use of Perl 5?]]

* [[Primer on Security and Value of Fuzzing]]

# Primer on Security and Value of Fuzzing

By [Jim Keenan](/jkeenan)

At the 2017 core hackathon we would benefit from having a **time-delimited**
discussion of how we handle security problems, how fuzzing helps us to detect
or resolve security problems and how much effort we should put into the
resolution of fuzzer-related tickets.

## Security

I'm not on the perl security mailing list -- and don't really want to be.  But
from time to time I see tickets suddenly appear in RT with a notation that
they are being made public because they are **not** dealing with security
issues.  That leads me to wonder:

- How does something get on the security list?
- How is an issue handled once it's there?
- How much time and effort does the security list require of us?
- Do we feel we are handling security problems effectively and efficiently?

## Fuzzing 

In RT this META ticket, [https://rt.perl.org/Ticket/Display.html?id=126546](https://rt.perl.org/Ticket/Display.html?id=126546),
holds a list of public issues detected by fuzzing.  As I write this proposal
there are 141 issues linked to the META ticket, 70 of which are marked
_resolved_.  We started getting these tickets in April 2015 and, by my
eyeball estimate, constitute the fastest growing type of RT issue in the past
two-and-a-half years.  (Our New+Open count now tops 1700.  In 2013 there was a
point where it dipped below 1300.)

My impression is that fuzzing is a technique primarily intended to detect
security vulnerabilities.  Apart from one presentation at ny.pm, I've had no
exposure to it myself.  What I'd be interested in learning at the hackathon is
a discussion of:

- What security benefits have we accrued from the fuzzing reports?
- Have there been non-security benefits from working on the fuzzing reports?
- How much time and effort does working on the fuzzing reports require?  Is that
work sustainable and does it detract from other things we need to work on?

# Need for t/porting/customised.t and improvements to sync-with-cpan

(proposed by [Dominic Hargreaves](/jmdh))

This is a frequent source of pain when maintaining perl packaging as it's an extra step whenever a dual-live module is touched. Can we eliminate the need to maintain `t/porting/customized.dat`? For Debian, all the information about deviations from upstream (= p5p in this context) is recorded by git. Why can't the same be true for p5p -> CPAN?

The description of this test says:

> customized.t checks that files listed in C<Maintainers.pl> that have been C<CUSTOMIZED>
> are not accidentally overwritten by CPAN module updates.

My understanding is that this is used by the `sync-with-cpan` tool which then uses it as a poor man's merge tool. However that tool also assumes we're running from a git checkout, so it would be a fairly straightforward task to rewrite this tool to use git for merging, which will hopefull make everyone's life easier (both Debian maintainers, and anyone running `sync-with-cpan`. Would this be a change others would feel happy with? Are there other uses for t/porting/customised.dat?