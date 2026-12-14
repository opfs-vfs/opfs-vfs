---
'@opfs-vfs/opfs-vfs': patch
---

Create missing parent directories before mounting the PGlite data directory. This fixes startup failures with ENOENT (errno 44) on PGlite 0.5.17.
