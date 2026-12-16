# secret-sweeper

[![tests](https://github.com/nabilaraf41/secret-sweeper/actions/workflows/test.yml/badge.svg)](https://github.com/nabilaraf41/secret-sweeper/actions/workflows/test.yml)

Find API keys, tokens and private keys in your project before someone else does. Including the ones you "deleted": git keeps every old commit.

```
$ python secret_sweeper.py --history
config.py:12  OpenAI key  sk-pro...
history 4f2a91c settings.py  GitHub token  ghp_a1...
```

Values are always masked, so the output is safe to paste in a chat or a CI log.

## Use

```
curl -O https://raw.githubusercontent.com/nabilaraf41/secret-sweeper/main/secret_sweeper.py
python secret_sweeper.py              # files git tracks, in this folder
python secret_sweeper.py --history    # plus every commit, on every branch
```

It exits with 1 if it finds something. One file, no dependencies, Python 3.8+.

## What it finds

AWS access keys · GitHub tokens · OpenAI and Anthropic keys · Google API keys · Slack tokens · Stripe live keys · Meta access tokens · private keys (`-----BEGIN ... PRIVATE KEY-----`)

A line with `secret-sweeper: ignore` in it is skipped, for test data and docs.

## Found one?

Deleting it is not enough. Anyone who cloned the repo already has it.

1. **Revoke the key first**, in the service it belongs to, and make a new one.
2. Move the new one to a `.env` file or your CI secrets, and add `.env` to `.gitignore`.
3. Cleaning it out of history (`git filter-repo`) is optional once the key is dead.

## Limits

- It only knows the formats above. A plain password like `admin123` won't be found.
- For a big company setup, [gitleaks](https://github.com/gitleaks/gitleaks) has hundreds of rules. This is the small version you can read in five minutes.
