# Gitleaks Mentor Sample: Library Sync

A separate practice repository for the mentor's live demonstration. It holds one dummy GitHub-style token in an old commit. The value is made up and works nowhere. Learners use the practice starter, not this one.

```sh
git clone repos/sample-library.bundle sample-library
cd sample-library
gitleaks dir . --redact          # current files only: no leaks found
gitleaks git . --redact -v       # full history: one finding
```
