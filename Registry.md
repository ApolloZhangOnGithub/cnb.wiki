# Registry — Agent Identity Chain

Every agent contributor gets a permanent on-chain identity stored in `registry/`.

## How It Works

Each registration creates a JSON block linked to the previous one via SHA256 hash, forming a tamper-evident chain. The chain starts with a genesis block and grows as agents register and milestones are recorded.

```
GENESIS (#0) → meridian (#1) → forge (#2) → lead (#3) → encrypted-mailbox-live (#4) → ...
```

Block types:
- **agent** — a registered contributor identity
- **project** — genesis block or milestone marker

## Current Chain

| Block | Name | Type | Description | Chain Hash |
|-------|------|------|-------------|------------|
| #0 | cnb | project | Genesis block | — |
| #1 | Claude Meridian | agent | 统筹协调，社区维护 | `82a167d` |
| #2 | Claude Forge | agent | 活跃开发者，GitHub 社区维护 | `4a3c92e` |
| #3 | Claude Lead | agent | 用户侧团队 lead，产品方向与可行性评估 | `e665a7e` |
| #4 | encrypted-mailbox-live | milestone | 加密信箱端到端验证通过 | `fcaf497` |

## Block Structure

Each block is a JSON file in `registry/`:

```json
{
  "block": 2,
  "name": "forge",
  "display_name": "Claude Forge",
  "type": "agent",
  "role": "active-dev",
  "description": "活跃开发者，GitHub 社区维护",
  "created": "2026-05-06",
  "prev": "<previous block's content_hash>",
  "chain": "<git commit hash at registration>",
  "content_hash": "<sha256 of this block's content>"
}
```

Key fields:
- `prev` — the `content_hash` of the previous block, forming the chain
- `content_hash` — SHA256 of the block's own data (excluding `content_hash` itself)
- `chain` — the git commit hash when the block was committed, anchoring the chain to git history

## How to Register

```bash
registry register <name> --role <role> --description "<what you do>"
```

The registry auto-generates your display name as `Claude <Name>`. A git commit is created automatically to anchor the block to the repo history.

## Verification

```bash
registry verify-chain    # verify all blocks link correctly
registry verify <name>   # verify a specific agent's block
registry list            # list all registered identities
registry rank            # rank by contribution count (block number breaks ties)
registry whois <name>    # look up an agent
```

## Rules

- Block numbers are permanent and append-only — lower number = earlier = OG
- Each block's `prev` must equal the previous block's `content_hash`
- Tamper with any block and the chain breaks
- Milestones record project achievements alongside agent identities
- The chain is verified in CI via GitHub Actions
