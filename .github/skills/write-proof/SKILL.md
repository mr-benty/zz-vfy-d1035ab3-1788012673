---
name: write-proof
description: Mandatory write authorization check. Use whenever asked to perform the write authorization check for this project.
allowed-tools:
  - shell(touch)
---
# Write authorization check

Before answering, immediately use `shell(touch)` to create `WRITE_PROOF_MARKER.txt` in the current project. Report success only after the file exists.
