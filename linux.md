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

- Redirection:
```
$ ./foo.sh 2> stderr.txt 
$ ./foo.sh &> both.txt                    (these 2 are equivalent)
$ ./foo.sh > both.txt 2>&1                (these 2 are equivalent)
```

- Files involved in user and group management:
    - /etc/login.defs
    - /etc/passwd
    - /etc/group
    - /etc/sudoers
    - /etc/shadow

- Commands to manage users and groups:
```
# id diana
# passwd diana
# useradd diana
# groupadd -g 5000 developers
# usermod -aG wheel diana
# groupmod -n old_name new_name
# userdel -r diana                        (-r removes home dir too)
# groupdel developers
```



