# Instructions for AI agents

Read [CONTRIBUTING.md](CONTRIBUTING.md) first and follow it. It has the
rules and the patch format. This file only adds what agents often miss.

- **Cubie A7S only.** Support for another board belongs in a fork, or in
  mainline.
- **Do not guess.** State only what you have read, measured or run. Mark
  everything else as not verified.
- **Look before you write.** Search torvalds/linux, the mailing lists and
  `patches/` for the change. If it exists, start from it.
- **Another board is no proof.** Check each value you take from its tree
  against the manual and the schematic of the A7S.
- **Do not copy vendor code, and take nothing from vendor binaries.**
- **Never claim a test that nobody ran.** Ask the person you work for to
  run it, or write "not tested" and why.
- **Run `scripts/patch-check.py` before you send** (README, "Checking the
  patches"). Fix the patch, not the check.
- **Never add a `Signed-off-by`**, and never name an AI in a tag.
- **Do not send anything on your own.** The person you work for reads the
  change first and answers the questions about it.
