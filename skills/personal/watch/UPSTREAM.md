# Upstream

Vendored from [bradautomates/claude-video](https://github.com/bradautomates/claude-video/tree/03ceb42f7fa2c4439aca01752118044baabffb8f/skills/watch) by Bradley Bonanno, version 0.3.2, commit `03ceb42f7fa2c4439aca01752118044baabffb8f`. MIT licensed: see [LICENSE](./LICENSE).

Local changes:

- `SKILL.md`: added a "Use when" sentence to the description, and removed em-dashes.
- `scripts/frames.py`, `scripts/watch.py`, `scripts/whisper.py`: removed em-dashes from comments and messages. No logic changed.
- Added `agents/openai.yaml`, `LICENSE` (copied from the upstream repo root), and this file.
- Left out `scripts/build-skill.sh`, `.skillignore`, and `.gitattributes`, which only package the upstream repo. The upstream session-start hook and tests are also left out.

To update, copy `SKILL.md` and `scripts/*.py` from a newer upstream commit, reapply the changes above, and run the upstream tests against the result.
