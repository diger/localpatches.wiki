Find in folder where you extract/bootstrap pkgsrc file named _mk.conf_ and edit.

Incert into file before _.end_ next code:
`.include "/path_to_localpatches/Haiku.mk.conf"`

After that you can try build package from pkgsrc:

```
$ cd pkgsrc/devel/memcached
$ /path_with_pkgsrc/bin/bmake install clean
```