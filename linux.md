# Miscellaneous Linux Notes

- Turn the effing beep off! In `/etc/inputrc`:
```
set bell-style none
```

- Add date to a file name:
```
$ cp foo.patch foo_$(date +%F).patch
```