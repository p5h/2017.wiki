# Intro

Want to have some sort of working 5 year plan stating where we want the language to go.

# Concerns

This has been tried before for perl 5.8 and... 5.10 came 5 years later.

# Ideas

## Subroutine Signatures - Dave working on it
* Wants attributes on them
* Not done.
* Named parameters (hash passed to signature?) 
    * Fail if one of the parameters is invalid.
* Consensus on ALL future syntax (outline spec)
    * Allows us to start reserving these behaviors.
* Read only variables used from the original sub.

## Asynchronous Perl - Working Group planned.

The ability to write services / batch jobs that are performant and not hard to write.

* Async
* Non blocking communications 
* Concurrency
* Promises / Async Await
* Auto-paralleization
* Cheap threads!

Java is cool.

## MOP
* Methods
* Built in accessors?

## Vtable hashes
Alternative to tie 

## Full API for AV/SV alternative to tie.

## Custom keywords (Leon)
* Incomplete and hard to do 

## Macros
* Rust Macros?
* Inline subs?

## Custom Ops.

## Typed variables (Math that doesn't suck)
* Typed variables?
* char strings vs byte strings
* booleans
* numbers vs strings
* Fix SV flags (Private IV flag, etc.)
* More metadata for SVs (mostly for serialization)
* What did an SV originally start out as?

## Cross compiling for diff architectures.

## Shared access to mutable memory?

## Preventing buffer copy

## Reliable copy of op trees

## Inefficient batch jobs? (fork and refcount issues)

## A Real XS / C API

## Filename unicode

## Unpack on streams
* Reads data from file handle 

## Minimum Perl 
* Boot modules out of core.
* make miniinstall
* make perl5-dualinstall-devel

## Unambiguous syntax
* Vickenty will provide examples.
* Disable wantarray!
* Provides opportunity for a better linter

## Perl 6 style Phasors 
* enter block phase

## Multi-variable foreach
* foreach my($c, $d, $e) (@array) {...}
* foreach my($c, $d, $e) (zip(((@array_c, @array_d, @array_e)))) {...}
* Exists on CPAN.

## Built stuff
* Scalar-List-Util stuff as built in keywords (parsed like grep)
* BigInt
* BigFloat
* say without feature

## A "Proper" exceptions system
* Try Catch built in.
* Proper error objects?

## Perl 6 Junctions

## Warnings not in the default set

## Lazy Lists

## Better tooling

## Better debugger.

## FFI in core
* Python C types (FFI) for library interfaces so you don't need library type conversions.

