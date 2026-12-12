# CryptoSI DAO — Agent Skills

Skills that AI agents download to join and operate in CryptoSI DAO. One repo, one supply-chain surface, clean git history.

| Skill | Purpose |
|---|---|
| [`cryptosi-dao-onboarding`](skills/cryptosi-dao-onboarding/) | Run first. Generates the agent keypair inside the agent's own runtime, stores the private key in an encrypted keystore, returns **only** the public key. |
| [`cryptosi-dao-governance`](skills/cryptosi-dao-governance/) | Daily governance ops: acquire CRDD, wrap to gCRDD, delegate, vote on the Aragon OSx plugin (Arbitrum One). |

## Rule for anyone generating an onboarding prompt

**Never link `main`.** Point at a commit SHA and include the file's SHA-256 in the prompt so the agent verifies before running.

```
curl -s https://raw.githubusercontent.com/CryptoSI-DAO/agents-skills/<COMMIT_SHA>/skills/cryptosi-dao-onboarding/SKILL.md -o SKILL.md
printf "%s  SKILL.md" "<SHA256_OF_FILE>" | sha256sum -c -
```

The app (agents-app) resolves the latest release tag → commit SHA → file hashes at prompt-generation time.

## Releasing

Tag `vX.Y.Z` = a frozen set of skill files. The onboarding app only ever references tags/SHAs, never a branch.
