Examples of using the command line tool:

### Mounting:
```
$ joinfs mount /path/to/one-of-the-volumes /mnt/stash
joined /path/to/disk1  {disk1} [..6a664faf87]
joined /path/to/disk2  {disk2} [..8229e7e4b0]
joined /path/to/disk3  {disk3} [..be83923215]
missing /path/to/disk4  {disk4} [..ca601d3fe2]
```

### Checking:
```
$ joinfs check
{disk1} metadata ok
{disk2} metadata ok
{disk3} metadata was outdated, updated.
{disk4} is missing
checking integrity 1/20000~ .. done
-> path/to/file does not satisfies ncopies (expected 2, has 1 in {disk1})
-> path/to/another-file does not satisfied location rule (not in {disk3})
```

### Synchronisation
```
$ joinfs sync
-> path/to/another-file does not satisfied ncopies rule (expected 3, has 2)
   copying from {disk1} to {disk2}
-> out-of-sync path/to/file
   copying newer from {disk1} to {disk2}
-> /path/to/video disk rule not satisfied
   copying from {disk1} to {disk2}
-> /path/to/file has a copy in {disk4} but disk is deprecated
   copying from {disk4} to {disk3}
- all files are sync now
```

### Deleting files
There is a caveat, if you delete one file from only one volumen (not via the Fuse FS), the nature of JoinFS will tend to assume the file needs consistency. So it will copy if again, therefore you can force delete a file with the command line tool:
```
$ joinfs delete a-file-inside-a-volume-or-wihtin-fuse
```
This will keep track of the deleted file and try not to recover it from other volumes (possibly offline ones too.)

### Cleaning
The only command that will delete files.
```
$ joinfs clean
-> /path/to/file has more copies than required by current ruleset
   deleting from {disk1}
   deleting from {disk2}
- space is usage is optimal
```

### Stats
```
$ joinfs stats
-> disk1 has 10GB (80% used) with 232 files
-> disk2 has 25GB (80% used) with 232 files
-> disk3 has 5GB  (10% used) with 23 files
-> disk4 is missing
```

### Balancing
```
$ joinfs set balance=size
$ joinfs set balance=files
$ joinfs set balance=percentaje

$ joinfs rebalance
balance policy is 'size'
-> moving path/to/file2 from {disk1} to {disk2}
-> moving path/to/file3 from {disk1} to {disk2}
-> moving path/to/file4 from {disk1} to {disk2}
-> no more change can make the balance smaller
```

### Adding and removing volumes
```
$ joinfs add    /path/to/disk-one /path/to/new/disk
-> disk added to joinfs
$ joinfs remove /path/to/disk-one /path/to/old/disk
-> deleting joinfs rules:
	-> disk: {disk}, deprecated: true
```

### Redundancy Rules
```
$ joinfs rule add /path/to/disk1 --pattern=*.avi --at-least-a-copy-in disk2
$ joinfs rule add /path/to/disk2 --pattern=*.avi --at-least-a-copy-in disk3
$ joinfs rule add /mount/fuse    --pattern=*.avi --ncopies=1
$ joinfs rule add /path/to/disk3 --pattern=*.txt --ncopies=*
$ joinfs rule add /path/to/disk4 --disk=disk4 --deprecated

$ joinfs rule list /path/to/disk-one
$ joinfs rule del  /path/to/disk-one --ruleno 4
$ joinfs rule del /path/to/disk-one --pattern=*.avi --at-least-a-copy-in disk2
```