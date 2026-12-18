---
description: Find API keys, tokens and private keys in this project and its git history
---
Run `pip install -q git+https://github.com/nabilaraf41/secret-sweeper` if `secret-sweeper` is not installed, then run `secret-sweeper --history $ARGUMENTS`.
Show the result. Never print or search for the full value of a key: the output is masked on purpose.
For each finding, say which service the key belongs to and that it must be revoked there first, since deleting it from the code doesn't help once it was pushed.
Then offer to move it to an environment variable and add `.env` to `.gitignore` (ask first). Never rewrite git history without asking.
