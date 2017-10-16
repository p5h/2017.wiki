# Debian Patch Review

These are the results of the patch collaborative patch review process on
Saturday and Sunday, where we went through all the patches Debian applies
to perl (as of 5.26.0) for changes

## Provide a sensible INSTALLDIRS default for modules installed from CPAN.

<https://github.com/ntyni/perl5/commit/84f867c7d223aeedc7705f0f4d6e2070dfd887ed>

This was generally considered a sensible change to be forwarded upstream.
It only applies for > 5.12.

**ACTION**: Forward patch upstream (CPAN).

## Remove overly restrictive `DB_File` version check.

<https://github.com/ntyni/perl5/commit/9fdf83b61c6b3f87b6b0798d8002b80852b4ad42>

Discussion mainly centred on whether all the `DB_` modules should be
removed from core. Several in the room thought that they should, but
I didn't sense a consensus.

**ACTION**: Open ticket proposing the removal on rt.perl.org.

## Replace generic man(1) instructions with Debian-specific information.

<https://github.com/ntyni/perl5/commit/7ada487949ce6612ca8ee59283ef9162b3b46254>

It was agreed that the second and third paragraphs are useful general
additions, with some tweaks.

**ACTION**: Submit proposed wording to rt.perl.org (or apply directly).

## Tweak enc2xs to follow symlinks and ignore missing @INC directories.

<https://github.com/ntyni/perl5/commit/072ed2a1ed64b9bedc8ebbfaed4ade5597337cf3>

Applicable upstream

**ACTION**: Open ticket against CPAN Encode dist

## Remove Errno version check due to upgrade problems with long-running …

<https://github.com/ntyni/perl5/commit/9528bc36d490cc59de156215f32c1949b2c4ee8b>

It was suggested that the calling applications should set
`PERL_BUILD_EXPAND_CONFIG_VARS` over time, which would eventually
allow this patch to be reverted.

**ACTION**: identify packages which rely on this behaviour in Debian.

## Note that libperl-dev package is required for embedded linking

<https://github.com/ntyni/perl5/commit/e2caf5332a9eb451eab40daea925f6c6504ffe95>

Debian-specific, no action needed.

## Respect umask during installation

<https://github.com/ntyni/perl5/commit/eb87a62aaab3c1184b980571f6e8fed00204666e>

This was intended to be upstreamble, but it was pointed out that it
will probably fail on Windows.

Yves offered to work on a better solution from the Extutils::Install
perspective.

**ACTION**: send email to the p5h list / Yves.

## Set umask approproately for site install directories

<https://github.com/ntyni/perl5/commit/b4d6d7d474369a9a26dd3f7b06d1a4bc4092ff2a>

Debian policy-specific change; no action needed.

## EU:MM: set location of libperl.a under /usr/lib

<https://github.com/ntyni/perl5/commit/c7b69ad11d277baf6036fb8b3e76ac19d605cc9b>

No note. Was there a discussion about whether libperl.a was needed
at all?

## Don't install .packlist or perllocal.pod for perl or vendor

<https://github.com/ntyni/perl5/commit/d69f535815c895f2c45cc0a707b98703a830546f>

There was quite a bit of discussion about this but no conclusion.
No action for now.

## Postpone `LD_LIBRARY_PATH` evaluation to the binary targets.

<https://github.com/ntyni/perl5/commit/81ca5875c0177ef86de66a8e0c75c941f909d001>

No conclusion on this discussion. This patch was possibly relevant to
other packagers, however.

## Debian policy doesn't install .packlist files for core or vendor.

<https://github.com/ntyni/perl5/commit/d3e02b519bb0f3542216fe64a3936524120b308e>

As above.

## Remove standard libs from `LD_RUN_PATH` as per Debian policy.

<https://github.com/ntyni/perl5/commit/ea52cc872ff470c6efeaba2b981f5b045c0edd3d>

This should be forwarded upstream for consideration.

## Set location of libnet.cfg to /etc/perl/Net as /usr may not be writable.

<https://github.com/ntyni/perl5/commit/bb19af6fd4aef799ec0cd4d29a1fcda2f7f0e586>

No action needed

## Tweak @INC ordering for Debian

<https://github.com/ntyni/perl5/commit/176d9df04126596f828d73c1de719532f574f20c>

There was some discussion about removing versioned INC altogether, as
probably noone uses it much.

## Prune the list of libraries wanted to what we actually need.

<https://github.com/ntyni/perl5/commit/a131d9a4671371735f38311cf10db6ed180c5705>

No discussion.

## Make perlivp skip include directories in /usr/local

<https://github.com/ntyni/perl5/commit/b6930185ca7cbdb088c6e4350da271f7a764811a>

No discussion.

## Point users to Debian packages of deprecated core modules

<https://github.com/ntyni/perl5/commit/f874f81407378e576172273abc39617a678b5af9>

No action needed.

## Squelch locale warnings in Debian package maintainer scripts

<https://github.com/ntyni/perl5/commit/0577c4f552af6787baefebec5b04e7dbb8b301a7>

No action needed.

## Skip tests specific to the upstream Git repository

<https://github.com/ntyni/perl5/commit/eabfbf5b72e5daa428caf4408680db518e5b48b1>

## List packaged patches in patchlevel.h

<https://github.com/ntyni/perl5/commit/0ce5ca3a2be2450dd3053eea968652306996044e>

Some discussion of having a generic custom-patchlevel.h. atoomic points
out that patchlevel.h includes its own interface for modifying itself
which could be an alternative approach:

<https://github.com/ntyni/perl5/commit/0ce5ca3a2be2450dd3053eea968652306996044e#commitcomment-25541899>

## Document that CCFLAGS should include $Config{ccflags}

<https://github.com/ntyni/perl5/commit/942072e0c461229f747a4e18bd598c500519097d>

## Configure CPAN::Distribution with correct name of html2text

<https://github.com/ntyni/perl5/commit/4c8ab88d8daef9ecfe3390c450e6c29bc1f68ffc>

"Maybe clarify".

## Invoke x-terminal-emulator rather than xterm in perl5db.pl

<https://github.com/ntyni/perl5/commit/e73bb980348ad698c51315858c3ca3ca0427a9f1>

Should be configurable with Configure setting.

## Fix CPAN::FirstTime defaults with nonexisting site dirs if a parent i…

<https://github.com/ntyni/perl5/commit/20f0cf33f07399719dafd73f063b20a3abc387f4>

Should be forwarded upstream.

## Memoize::Storable: respect 'nstore' option not respected

<https://github.com/ntyni/perl5/commit/eaa288974742ca2be0b1870b5813bec4dc162894>

Sawyer agreed to prod upstream

## Skip a regeneration check in unrelated git repositories

<https://github.com/ntyni/perl5/commit/730025ef20bc9dcc8500fc27caaa51ec288a764e>

Debian can probably drop this patch.

## Pass LD settings through to subdirectories

<https://github.com/ntyni/perl5/commit/f32037d62febb9fedeff471dee313332dc739278>

Reopen CPAN ticket/conversation upstream

## Make EU::MakeMaker honour MANnEXT settings in generated manpage headers

<https://github.com/ntyni/perl5/commit/9dc51d0ff564950f3b3c268587e1f529c3943b7d>

Open CPAN RT ticket.

## Work around Debian Bug#796798

<https://github.com/ntyni/perl5/commit/9822e79694f8f6cff730c315513e71a1bd3bb6f9>

Should be forwarded upstream.

## Fix a scoping issue with "no autodie" and the "system" sub

<https://github.com/ntyni/perl5/commit/64e767a01c3f4566bf68cf403483473dd4c0ebcf>

Has been merged, but needs a release. Ping Sawyer about this.

## Fix POD errors in Memoize

<https://github.com/ntyni/perl5/commit/d3848f10844eea534b24831f1477e54fbd4ac128>

## Fix t/op/stat.t failures on hurd

<https://github.com/ntyni/perl5/commit/a1445ebbb2a414045f3e8a6eb55e279d282b64fd>

Should be forwarded upstream.

## Math::Trig: clarify definition of `great_circle_midpoint`

<https://github.com/ntyni/perl5/commit/b79be88981c28f8f8c80070960d12081603ffda9>

Ping Sawyer about this.

## Math::Trig: add missing SEE ALSO

<https://github.com/ntyni/perl5/commit/51228f00e10199614e944c970139be0ad8bc135d>

Ping Sawyer about this.

## Math::Trig: document angle units

<https://github.com/ntyni/perl5/commit/6238e6239dee4890c5f6f92fc659d50485380278>

Ping Sawyer about this.

## CPAN: Add link to main CPAN web site

<https://github.com/ntyni/perl5/commit/bdf29ed570971bb256ff3b7e530d2fd029aeb337>

## Time::Piece: Improve documentation for `add_months` and `add_years`

<https://github.com/ntyni/perl5/commit/5aa29800ce0a9fbcb2ab0da941c99887d3bc81c8>

Already merged, no action needed.

## Make perllocal.pod files reproducible

<https://github.com/ntyni/per:l5/commit/eb6e678b6de4f834f55484008fc682e8643e2e03>

Forward upstream.

## File-Path: Fix test failure in Hurd due to hard-coded ENOENT

<https://github.com/ntyni/perl5/commit/3b6df48ae60ff3c5d4246407a06a90653b1780d4>

Fixed upstream already.

## Temporarily lower the optimization of op.c on hppa due to gcc-6 problems

<https://github.com/ntyni/perl5/commit/fa7b99f35526789b39dc0e8fd633643c9f3675ed>

should be upstream - some discussion about exact implementation

## Generate man pages with UTF-8 characters

<https://github.com/ntyni/perl5/commit/534776a875a51b761b443cc59cdda4e125597f8f>

## Prevent directory chmod race attack.

<https://github.com/ntyni/perl5/commit/a6cddaee5de901c8bf46195725b5f896e1a32716>

## Correct the order of tests of chmod(). (#294)

<https://github.com/ntyni/perl5/commit/bc17879216cf68ac3281100d720399ece21bfc03>

## Withdraw part of commit 5d9947fb445327c7299d8beb009d609bc70066c0, whi…

<https://github.com/ntyni/perl5/commit/145c56e7127286d0bdfa614d227122a2844941fa>

No action

## provide a default value for optional arguments

<https://github.com/ntyni/perl5/commit/4c6ed867b4b6934b7161e764c122a1c29c4681e5>

No action.

## Fix issue #122068.

<https://github.com/ntyni/perl5/commit/f6c43fc0dfd87067f7420869c1d08dd47881bcc3>

No action.

## Reset inside subtest maintains parent

<https://github.com/ntyni/perl5/commit/7349d4b96345097d522467078e61965cf4a04146>

No action needed.

## Lower the optimization level of opmini.c on hppa

<https://github.com/ntyni/perl5/commit/b06e2832af6fad862711f43f3718091567d59bfa>

should be upstream - some discussion about exact implementation as above

## Also lower the optimization level of op.c and opmini.c on sh4

<https://github.com/ntyni/perl5/commit/26b652306a5e5c9e0310bb0298afd8c9bcfd53d9>

should be upstream - some discussion about exact implementation as above

## fix RT-92793: bug in SYNOPSIS

<https://github.com/ntyni/perl5/commit/2a0e0aa04a00116b20dee525b441bd2f644e947e>

## Update customized.dat for files patched in Debian

<https://github.com/ntyni/perl5/commit/0cc67d10d2201cfc39dbfed4c7300203716f16ee>

## Fix perldoc terminal escapes when sensible-pager is less

<https://github.com/ntyni/perl5/commit/1d53fbb4f5b6e4f810e0860e0e81dee0e9a8e55d>

Sawyer offered to upstream this.
