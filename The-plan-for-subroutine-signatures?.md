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
```

:attributes
```perl
    my $x :shared;
```

using $foo? as shortcut for $foo=undef and $? for $=
