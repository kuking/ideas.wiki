# The Problem
After years, I have built a big collection of hard disks, neither ZFS or X-Raid will be useful for building a redundant storage, given all of them are mostly of different sizes. And I don't want to plug them all together, all the time. Still, I would like to have a redundant storage for my data-hoarding hobby. I'm not interested in high specs but more of a simple long-term solution using 'of the shelf' tools.

# Alternatives
_You can skip to the next section, the following ponders alternatives._

* Buy more disks of the same size. I can't justify it, given all the relatively useful disks I have laying around.
* Do some manual rsync' scripts. Too manual.
* Try to use ZFS or RAID by creating smaller but equally sized volumes i.e. 512GB, so a 2TB disk would have 4 volumes. This can get very complicated very quickly (have to be careful to maintain redundancy.).
* Use BTFS... Well, yes... when it becomes stable ([status](https://btrfs.wiki.kernel.org/index.php/Status) page).
* Use [CEPH](http://ceph.com), GFS, [Lustre](http://lustre.org)... All of them are not trivial to maintain, i.e. Adding or removing storage requires planning, most of the times you are a few servers, all disks have to be online, etc.

# The simple (Lazy?) solution

>  Join a bunch of standard volumes (i.e. ext4, exFAT, etc) together and present them as one filesystem; redundancy is achieved by maintaining copies of the files in different volumes, based on rules.

a visual example:

```
{vol1} +-movie-1.avi + {vol2}
       |-movie-2.avi + {vol2}
       \-openbsd.iso + {vol3}

{vol2} +-movie-1.avi + {vol1}
       |-movie-2.avi + {vol1}
       \-debian.iso  + {vol3}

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

So, to put it simple, the files are spread in different volumes. The redundancy is achieved by duplicating files (like RAID1), but this simplicity adds its load of convenience: the underlying volumes continue to be normal volumes, you can go and grab files from them, or just copy files into it, without having to use JoinFS at all. i.e. {vol3} is the ISO images disk, you can set a rule that all the ISO files have to have one copy that removable disk, so it is easier for you for when you install a new server, you can grab the removable disk, knowing that JoinFS will keep a copy of all the isos there. This also works the other way around, you can copy new isos into the disk, and JoinFS will make redundant copies into other disks when the opportunity arises.

## Pros
* You are using the trusted filesystems, i.e. fsck works. You don't need to mount every disk, you can just go there. JoinFS works 'on top' of it by keeping redundant copies.
* Partially mounted is fine, and encouraged: adding or removing volumes, or even mounting the FS without all the volumes is possible, it does not triggers inconsistency or recovery scenarios.
* Rule based system for file reducancy i.e. folder /new_movies/ should be copied in full to the 'removable' disk... "/family/" folder should keep at least three copies.
* Because files are relatively smaller than the disks, it is possible to maximise the utilisation of all the disks.
* Easy to replace disks, just copy the contents to a new one, or just remove the disk from the JoinFS and force a JoinFS sync.
* It is absolutely fine to use the underlying file-system while JoinFS is working.
* Remote storage is a real possibility soon-ish.

## Cons
* It is not meant to be IO intensive, but if you need IO you are free to use the underlying volumen.
* It does simple data duplication, this means, you get half the storage you put into.
* Synchronisation is not transparent (actually a feature!)
* No snapshots, no compression, no encryption. All these features are left to the underlying volume.

# Only Two Moving Parts: a Fuse module and a command line tool

## Fuse Module
It is an optional module that can be used to mount all the volumes together, and see an joined representation.
When creating new files, It will follow the rules for duplicating them.
But, given that the joinfs can be partially mounted, it does not force consistency.

## the joinfs command line tool
It can be used to set rules, and more importantly, to verify and enforce redundancy rules. Because JoinFS can be partially mounted, this is a way to manually trigger the de-duplication. [see the command line examples here|joinfs:sh]
The redundancy is meant to be enforced when all the volu
