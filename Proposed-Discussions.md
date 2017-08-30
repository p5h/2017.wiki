# Distros

Technically we'll have Representatives from the following distros: Debian, cPanel, Booking. I'm not sure who else maintains a distro of sorts.

I [(Todd)](/toddr) for one would like to see a presentation then discussion about what patches these distros apply and why. Maybe also a explanation discussion of configuration options during build. My feel is that this might help porters with planning, etc.

* [[What Can We Do to Reduce Obstacles to the Use of Perl 5?]]

# What Can We Do to Reduce Obstacles to the Use of Perl 5?

By [Jim Keenan](/jkeenan)

## The Problem

For the purpose of this discussion I'm going to take as given that usage of
Perl 5, especially for new projects, has declined significantly in the past
five years.

A variety of explanations could be offered for this decline.  For instance,
going back much farther than five years, we would hear complaints such as:
"It's so hard to hire good Perl developers."  Even assuming that was true,
it's not a problem that is within the scope of the Perl 5 Porters to solve.

However it's quite possible that in 2017 problems with the core language
itself are an obstacle to adoption of Perl 5 for new software projects.  Such
problems would fall within P5P's scope.  We have to identify such problems,
determine which can be solved and which cannot and address those that can be
solved.

Notwithstanding having participated in P5P for five years, I can't claim to
have a good understanding of the core language's problems and limitations.  So
what follows is a series of observations -- the accuracy of which would have
to be judged by others -- and some suggestions for additional research.

## Possible Obstacles to Adoption of Perl 5 in New Software Projects

- Long-term changes in information technology moving away from places where Perl 5 is usable

    From the creation of the World Wide Web in the early 1990s through 2007, the
    main way that people interacted with information technology, whether as
    individual consumers or in the course of employment, was through the GUIs of
    personal computers (whether desktop or laptop).  Perl 5 experienced
    tremendous growth during the first half of this period because it was well
    suited to this stage of technological development.

    Since 2007, however, people have shifted from PCs to smart phones as their
    principal way of interacting with IT.  This is absolutely true for individuals
    and increasingly true for companies.

    To the best of my knowledge Perl 5 has no role whatsoever in mobile
    technology.  We're not on IOS and never really got going on Android.  So we've
    missed out on the biggest area of IT evolution in the past decade.

- Perl 5 does not run on VM software layers

    As far back as 2001 we acknowledged that Perl 5 did not run on the JVM.
    Granted, the JVM may not have been very good in those days.  But (a) that
    didn't stop Python and other languages from being ported to the JVM; and (b)
    the JVM improved.  ([https://en.wikipedia.org/wiki/List\_of\_JVM\_languages](https://en.wikipedia.org/wiki/List_of_JVM_languages))

    To the best of my knowledge Perl 5 does not run on the LLVM, even though other
    high-level dynamic languages have been ported to that technology
    ([https://en.wikipedia.org/wiki/LLVM](https://en.wikipedia.org/wiki/LLVM)).

    It is certainly fair for technological decision-makers to ask, "Why should we
    consider your language when your long-term rivals can run on these VMs and you
    still cannot?"

- Perl 5 does not run in browsers

    Though there will certainly be competition for Javascript in this area in the
    future -- cf. Randal L Schwartz's talk at TPC-NA-2017 about Google's use of
    Dart ([https://www.youtube.com/watch?v=cDMMF\_b7Kbs](https://www.youtube.com/watch?v=cDMMF_b7Kbs))
    \-- Perl 5 is likely to have no role in this competition.

Assuming that the observations above are true, Perl 5's niche will continue to
grow relatively smaller in coming years.

## P5P Has Little Idea as to What Major Perl Users Want

In June I attended a meetup in New York City where a speaker was promoting
MariaDB.  For me the most interesting thing in the presentation was a slide
which showed the large number of major IT organizations which had contributed
significant code to MariaDB's code base
([https://mariadb.org/about/supporters/](https://mariadb.org/about/supporters/)).  That list included behemoths like
Google and Facebook, but also smaller companies like Booking.com.

I thought to myself, "We get code contributions from _people_ who work at
companies like Booking, and such companies frequently give our efforts
financial support.  But we rarely get code contributions from _the companies
themselves_.  Nor do we have any idea what _the companies_ might find lacking
in Perl or what limitations in the core language steer them away from choosing
Perl 5 for new project implementations.

It is certainly true that employees of, say, Booking, contribute to the core
distribution and have an impact on the core's evolution.  But, at the level of
P5P or rt.perl.org, those contributions only appear as the ideas of individual
contributors such as Yves Orton, Abigail and Sawyer X.   They are not (at
least publicly) presented as "improvements which Booking's IT organization
wants from Perl."

cPanel is a somewhat different case, in two ways.  First, cPanel's security
team communicates directly with P5P (and with CPAN contributors such as myself
in my role as maintainer of File-Path).  Second, cPanel acknowledges that it
heavily customizes the perl they use and that there are areas (e.g., `B`)
where they want specific improvements in the core and are willing to
contribute to such improvements
([https://rt.perl.org/Ticket/Display.html?id=130087](https://rt.perl.org/Ticket/Display.html?id=130087)).

But apart from these two organizations, do we know what our major users want?
Do we know why even they might not choose to use Perl 5 for new projects?

At TPC-NA-2017 in Alexandria, Virginia, this week, I attended a presentation
by Arthur "Frew" Schmidt entitled "Scalability, Reliability and Performance at
ZipRecruiter."  In the course of that talk Frew stated that there were certain
areas in which ZipRecruiter found Perl's "memory usage" to be "high" and where
Perl "didn't provide the tools" to address the problem.  (Note:  I'm
paraphrasing from memory and notes here.)

What struck me about this was not the technical problem itself, which was
beyond my skill set to understand.  Rather, it was the fact that a major
Perl/CPAN contributor, speaking both for himself and his employer (which, in
turn, is a major Perl user and supporter) was publicly pointing out a weakness
in the core language itself!

Later in the conference I buttonholed Frew and asked him to write up a more
detailed description of this problem and to do so soon so that it could be a
topic of discussion at the Perl 5 Core Hackathon in October.  He agreed to do
so.  He did so in this post to the p5p list:
[https://www.nntp.perl.org/group/perl.perl5.porters/2017/08/msg245978.html](https://www.nntp.perl.org/group/perl.perl5.porters/2017/08/msg245978.html).

We need more feedback like this.  We need to be able to talk with technology
decision-makers -- usually, but not always, CTOs -- about:

- What problems they find with the Perl 5 they currently use; and
- What could persuade them to use more Perl 5 in the future, especially
for new projects.

I concede that even if we had this feedback from major users and had the core
evolve to respond to that feedback, it might be too late for us to recover
lost ground.  My impression is that, unlike in 1997 or 2007, in 2017 the
evolution of IT is being driven much more by huge companies like Amazon,
Apple, Facebook, Google and Microsoft -- companies in which Perl has little
entree.

But unless we face these problems the next generation of software developers
will never get to experience the joy of working with Perl 5 in real world IT.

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