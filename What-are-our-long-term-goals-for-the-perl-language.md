# Intro

Want to have some sort of working 5 year plan stating where we want the language to go.

# Concerns

This has been tried before for perl 5.8 and... 5.10 came 5 years later.

# Ideas

## Asynchronous Perl

* Async
* Non blocking communications 
* Concurrency
* Promises / Async Await

Java is cool.

## MOP
* Methods
* Built in accessors?

## Vtable hashes
Alternative to tie 

## Full API for AV/SV alternative to tie.

## Subroutine Signatures (Leon)
* Wants attributes on them
* Not done.
* Named parameters (hash passed to signature?) 
    * Fail if one of the parameters is invalid.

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

##