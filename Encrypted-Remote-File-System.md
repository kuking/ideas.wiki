# Problem
Dubious cloud providers, compromised boxes, sensible 'hot' and 'live' data. A server can store and retrieve files without really having to decode its contents, indexing and accessing does not requires understanding what it is inside the file.

Cloud storage providers require accounts, and some level of trust in 3rd parties, either people or software, or both. This is more than we feel comfortable with.

# Solution
SSHFS + Local Encryption. Similar to what ecryptfs does locally.
Files are stored encrypted in the non-trusted remote server, the key is always kept locally.

# Strengths
- Key never reaches remote storage server.
- Content can be copied with tools like rsync from remote-to-remote server.
- Still holds local file system semantics, i.e. one encrypted file = one file, no higher level filesystem.

# Weaknesses
- Because one encrypted file is one real file, the folder structure, and file sizes are leaked.
- An active attacker (a person with access to the box) can still delete or alter files.
- An active attacker replacing the erfs binary can try to attack the client binary

# Usage examples
```
$ erfs mount user@remote.not.trusted.com:/path/to/vol /mnt/local
$ erfs umount /mnt/local
```
