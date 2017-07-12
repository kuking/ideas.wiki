# /.jbov.metadata
The following file should be the same in every JBOV volume. The `uniqid` is the same for the whole JBOV set.
```
{
  "cname": "vault",
  "uniqid": "456e1ae43787172db0e5e05ecbeeb41847e3354e6dd4f30fe9854bddf22d5a12",
  "last-mount-point": "/volumes/vault"
  "disks": [
    {
      "cname": "disk1",
      "uniqid": "8229e7e4b0be83923215fca601d3fe20fda51351d61f00213ab15e6a664faf87",
      "last-mount-point": "/volumes/disk1",
      "deprecated": true
    },
    {
        "cname": "disk2",
        "uniqid": "ds29e7e4b0be83923215fca601d3fffffda51351d61f00213ab15e6a664faf87",
        "last-mount-point": "/volumes/disk2"
    }
  ],
  "rules": [
      {"pattern": "*.avi", "at-least-a-copy-in": "disk2"},
      {"pattern": "*.avi", "at-least-a-copy-in": "disk3"},
      {"pattern": "*.avi", "ncopies": 1},
      {"pattern": "*.txt", "ncopies": "*"}
  ],
  "deleted": {
    "/one-file": { "ts": 1234, "pending": ["disk1", "disk2"]},
    "path/to/other": {"ts": 34343, "pending": ["disk3"]}
  }		
}
```

# /.jbov.uniqid
a one line text file with a uniqid for this particular volume:
`8229e7e4b0be83923215fca601d3fe20fda51351d61f00213ab15e6a664faf87`

# /.jbov.lock
A simple lock file so a JBOV set is not mounted twice at the same time.