Proposed by [Jim Keenan](/jkeenan)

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

**_SUMMARY OF DISCUSSION_**

This topic was discussed at the hackathon on Sunday, October 15.  Participants who are on the Perl security mailing list briefed others on the ways in which security issues are handled.  There appears to be room for improvement in these procedures, particularly with respect to minimizing the amount of time between public disclosure of a security problem and committing a patch for that problem to blead.  In addition, we can improve communications with downstream vendors and packagers.  In this respect, comments from the Perl Debian maintainers in attendance were valuable.

The impact of fuzzing on the count of New and Open bug tickets in RT was noted.  Dave Mitchell reported that he does read all fuzzing-related tickets but prioritizes those with security implications for quicker handling.  No one feels that the burden of responding to fuzzing-related tickets is currently excessive.