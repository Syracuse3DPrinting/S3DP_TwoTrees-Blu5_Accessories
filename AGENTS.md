# Agent instructions

This repository holds SOLIDWORKS parts and their STL exports for Twotrees BLU-5
accessories. The README lists every part and file.

## Commits and attribution

- No AI attribution anywhere: not in commit messages, pull request, issue or
  release text, code comments or workflow comments. That means no co-author
  trailer naming an assistant, no "generated with" footer, no session link.
- Commits use GitHub's noreply address (the configured identity), never a
  personal address.
- Turn the hooks on in every new clone: `git config core.hooksPath .githooks`.
  They run `scripts/attribution-check.sh` on each commit message and push.
- The Attribution workflow (`.github/workflows/attribution.yml`) runs the same
  check on every push and pull request.
