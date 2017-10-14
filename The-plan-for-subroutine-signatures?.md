* signature:

need to define the syntax and where we want to go

```perl
sub f ( $x, $y = $x + 1, @others ) { }
sub f ( Foo $x, Bar $y ) { }

my Type $x;
```
- and/or whatever moose requires

```perl
sub f ( $x is ro ) { }
sub f ( $x is copy ) { }
sub f ( $x is rw ) { }
	is OTHER
```

copy verses alias ( verses ro) and/or refalias
```
	is rw;
	is OTHER;
        maybe :const makes a RO copy
```

:attributes
```perl
    my $x :shared;
```

using $foo? as shortcut for $foo=undef and $? for $=


@_ settings and how to say whether it should be suppressed and if modified in default blocks does it affect later parts of sig

'#' args and/or arg present (e.g. get vs set)

```perl
sub foo($self, $x?, ?$is_x, $bet = 1) {
   $x = 1;
   if ($?x) { ... }

   eval '$?x';
   if ( $x ) { ... }
   
   bar($x);
}

```


```
sub foo($self, $x? : passed($is_x), $bet = 1) { ... }
```

should `sub fo ($x,$y)` croak rather than warn ? => should croak

are earlier vars assigned to and visible to later default blocks ? => yes

goto into def expr or out of def expr
   undefined behaviour
   croak at compile of easy to do so
   may well croak at runtime with 'cannot find label' even if it can ditto next, redo last.


return, exit, fork ???
die ok
exit ok

```perl
my $x //= do { return } # should not this by my $x // return;
my $y ...

sub f ($a = do { goto C }, $b = {$saw_b = 1 }, $c = do { goto MAIN }) { ... }

```

swap attributes and signature? (or allow in either position?)

```perl
   sub f :method (...)
   sub f (...) :method <== we prefer this
```

* a pluggable signature API? 
=> No

* introspection API

  we like a RO view from the outside


* Named parameters
