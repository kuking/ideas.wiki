# Problem
Dubious cloud providers, compromised boxes, sensible 'readable' data in 'others people computer'. In reality, a server can store and retrieve files without really having to decode its contents, indexing and accessing does not requires understanding what it is inside the file.

Cloud storage providers require accounts, and some level of trust in 3rd parties, either people or software, or both. This is more than we feel necessary.

# Solution
SSHFS + Local Encryption. Similar to what ecryptfs does locally.
Files are stored encrypted in the non-trusted remote server, the key is always kept locally, decryption and encryption happens locally.

# Strengths
- The keys are never in the remote storage server.
- Content can be copied with tools like rsync from remote-to-remote server.
- Still holds local file system semantics, i.e. one encrypted file = one file, no higher level filesystem.

# Weaknesses
- Because one encrypted file is one real file, the folder structure, and file sizes are leaked.
- An active attacker with access to the box can still delete or alter files, making them unavailable. 
- An active attacker replacing the erfs binary can try to actively attack the client binary.

# Opportunities
- Using ssh to establish a session, then switching to udp/tdp a la mosh. It would make a nice roaming filesystem.
- Filling gaps with current tools, i.e. encfs over sshfs.
- Make it ultra secure at the expense of space: 1 mac per block, derived keys per folder, so no master-key is reused in everything. This also makes it easy to change passwords, only need to re-encrypt the folder-password.

# Threats
- Make crypto-fundamentalists angry ... they are always angry anyway. Everything is provided with good-effort trying to do the best, open to constructive critics.

# Filling weaknesses gap
- Integrity can be guaranteed from the client size, file deletions or changes can be detected, misbehaving server-side software can be detected and stop.

# Usage examples
```
$ erfs mount user@remote.not.trusted.com:/path/to/vol /mnt/local
$ erfs umount /mnt/local
```


# Alternatives
```
sshfs -o uid=1000,gid=1000,idmap=user host:/home/ed/sshfs /home/ed/tmp/sshfs
encfs /home/ed/tmp/sshfs/encfs /home/ed/tmp/une
```
That actually works. But apparently encfs is not 'up to standards': https://defuse.ca/audits/encfs.htm
But there are hopes it will be fixed: https://github.com/vgough/encfs/labels/2.x%20candidate