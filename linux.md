# Miscellaneous Linux Notes

- Turn the effing beep off! In `/etc/inputrc`:
```
set bell-style none
```

- Shell expansion example:
```
$ mv foo.patch foo_$(date +%F).patch
$ ls foo*
foo_2015-10-17.patch
```

- Brace expansion example:
```
$ touch foo_{1..3}
$ ls foo*
foo_1	foo_2	foo_3
```
