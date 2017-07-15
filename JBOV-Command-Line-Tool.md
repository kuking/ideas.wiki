Examples of using the command line tool:

### Creating:
```
$ jbov create jbov_name vol1_name:/mnt/vol1 vol2_name:/mnt/vol2 [...]
-> created {jbov_name:~3d4a}
-> added {vol1_name:~4fe3196481:/mnt/vol1}
-> added {vol2_name:~a85d86bc2a:/mnt/vol2}
-> set default rule: pattern=* ncopies=2
```

### Mounting:
```
$ jbov mount /mnt/stash /path/to/one-volumen /path/to/another-volumen [...]
online /path/to/disk1  {Hitachi_2TB:~423ae9c8bf}
online /path/to/disk2  {Seagate_1TB:~8229e7e4b0}
online /path/to/disk3  {Portable1TB:~be83923215}
offline /path/to/disk4  {Old512GB:~ca601d3fe2}

Some of the volumes for this jbov could not be found; if they are available in another path, please provide it as argument.  ```
The tool will automatically scans for mounted devices if a volume is missing.

### Checking:
```
$ jbov fsck
{vol1} metadata ok
{vol2} metadata ok
{vol3} metadata was outdated, updated.
{vol4} is missing
checking integrity 1/20000~ .. done
-> path/to/file does not satisfies ncopies (expected 2, has 1 in {vol1})
-> path/to/another-file does not satisfied location rule (not in {vol3})
```

### Synchronisation
```
$ jbov sync
-> path/to/another-file does not satisfied ncopies rule (expected 3, has 2)
   copying from {vol1} to {vol2}
-> out-of-sync path/to/file
   copying newer from {vol1} to {vol2}
-> /path/to/video disk rule not satisfied
   copying from {vol1} to {vol2}
-> /path/to/file has a copy in {vol4} but disk is deprecated
   copying from {vol4} to {vol3}
-> /path/to/extra-copy has more copies than required. Would be deleted if called with -d.
- all files are sync now
```

### Deleting files
There is a caveat, if you delete one file from only one volumen (not via the Fuse FS), the nature of JBOV will tend to assume the file needs to be recovered from another volume to maintain consistency. So when deleting a file outside the Fuse mountpoint, the command line tool is required:
```
$ jbov delete a-file-inside-a-volume-or-wihtin-fuse
```
This command will remember that the file should not be recovered from other volumes copies. 

### Stats
```
$ jbov stats -d
-> {vol1:~423ae9c8bf:/mnt/vol1} has 10GB (80% used) with 232 files
-> {vol2:~8229e7e4b0:/mnt/vol2} has 25GB (80% used) with 232 files
-> {vol3:~be83923215:/mnt/vol3} has 5GB  (10% used) with 23 files
-> {vol4:~ca601d3fe2} is offline

With the online devices, the redundancy rules are satisfied for 98% of the files. (Use -d for more details.)
-> path/to/file.mkv ncopies rule not satified (expected 2, has 1)
-> path/to/other.mkv ncopies rule not satified (expected 2, has 1)
```

### Balancing
```
$ jbov set balance=size
$ jbov set balance=files
$ jbov set balance=percentaje

$ jbov rebalance
balance policy is 'size'
-> moving path/to/file2 from {disk1} to {disk2}
-> moving path/to/file3 from {disk1} to {disk2}
-> moving path/to/file4 from {disk1} to {disk2}
-> no more change can make the balance smaller
```

### Adding and removing volumes
```
$ jbov vol add /path/to/a/jbov/volume vol_name:/path/to/new/vol
-> volume {vol_name:~38a8ebf651:/mnt/vol3} added to {jbov_name:~4d4a:/mnt/jbov}

$ jbov vol del /path/to/a/jbov/volume [vol_name|~38a8ebf651|/path/to/volume]
-> volume {vol_name:~38a8ebf651:/mnt/vol3} deleted from {jbov_name:~4d4a:/mnt/jbov}
-> jbov sync is likely required.

$ jbov vol deprecate /path/to/volume
```

### Redundancy Rules
```
$ jbov rule add jbov_name  --pattern=*.avi --at-least-a-copy-in disk2
$ jbov rule add /mnt/a_vol --pattern=*.avi --at-least-a-copy-in disk3
$ jbov rule add /mnt/jbob  --pattern=*.avi --ncopies=1
$ jbov rule add jbov_name  --pattern=*.txt --ncopies=*

$ jbov rule list jbov_name

$ jbov rule del  jbov_name  --ruleno 4
$ jbov rule del  /mnt/a_vol --pattern=*.avi --at-least-a-copy-in disk2
```