# The Problem
After years, I have built a big collection of hard disks, neither ZFS or X-Raid will be useful for building a redundant storage, given all of them are mostly of different sizes. And I don't want to plug them all together, all the time. Still, I would like to have a redundant storage for my data-hoarding hobby. I'm not interested in high specs but more of a simple long-term solution using 'of the shelf' tools.

# Alternatives
_You can skip to the next section, the following is an argument for JoinFS._

* Buy more disks of the same size. I can't justify it, given all the relatively useful disks I have laying around.
* Do some manual rsync' scripts. Too manual.
* Try to use ZFS or RAID by creating smaller but equally sized volumes i.e. 512GB, so a 2TB disk would have 4 volumes. This can get very complicated very quickly (have to be careful to maintain redundancy.).
* Use BTFS... Well, yes... when it becomes stable ([status](https://btrfs.wiki.kernel.org/index.php/Status) page).
* Use [CEPH](http://ceph.com), GFS, [Lustre](http://lustre.org)... All of them are not trivial to maintain, i.e. Adding or removing storage requires planning, most of the times you are a few servers, all disks have to be online, etc.

# The simple (Lazy?) solution

>  Join a bunch of standard volumes (i.e. ext4, exFAT, etc) together and present them as one filesystem; redundancy is achieved by maintaining copies of the files in different volumes.

a visual example:

```
{vol1} +-movie-1.avi + {vol2}
       |-movie-2.avi + {vol2}
       \-openbsd.iso + {vol3}

{vol2} +-movie-1.avi + {vol1}
       |-movie-2.avi + {vol1}
       \-debian.iso + {vol3}

{vol3} +-openbsd.iso + {vol1}
       \-debian.iso  + {vol2}
```
Unified filesystem will show:
```
{joinfs} +-movie-1.avi
         |-movie-2.avi
         |-openbsd.iso
         \-debian.iso
```

So, to put it simple, the files are spread in different volumes. The redundancy is achieved by duplicating files (like RAID1), but the simplicity adds its load of convenience: the underlying volumes continue to be normal volumes, you can go and grab files from them, or just copy files into it, without using JoinFS at all. i.e. {vol3} is the ISO images disk, you can set a rule that all the ISO files have to have one copy that removable disk, so it is easier for you for when you install a new server, you can grab the removable disk, knowing that JoinFS will force a copy of all the ISOs there.

## Pros
* You are using the trusted filesystems, i.e. fsck works. JoinFS works 'on top' of it by copying files to maintain redundancy.
* Adding or removing volumes, or even mounting the FS without all the volumes is possible, it does not triggers inconsistency or failure scenarios. i.e. you can have all your music in two external USB disks (you can set special rules for it.), but if you want to get one movie, you don't need to plug them!
* Rules to set special allocation of files, i.e. folder /new_movies/ should be copied in full to the 'removable' disk. or "doc files" keep at least three copies.
* Because files are relatively smaller than the disks, it is possible to maximise the utilisation of all the disks.
* You can just go and copy files in the underlying filesystems without disrupting the "Joined" filesystem (more on this later).
* Can add and remove volumes, rebalance them, add extra storage, remote storage.

## Cons
* It is not meant to be IO intensive, but if you need IO you are free to use the underlying volumen.
* It does simple data duplication.
* Synchronisation is not transparent (actually a feature!)


i.e.