# Substrate Claude Code Skills

A collection of [Claude Code](https://claude.ai/code) skills for Substrate / Polkadot SDK development.

These skills give Claude deep context about Substrate patterns, conventions, and best practices so it can help you build, test, review, and maintain FRAME pallets and parachain runtimes.

## Skills

| Skill | Description |
|-------|-------------|
| [runtime-configurator](skills/runtime-configurator/) | Wire pallets into runtimes: `construct_runtime!`, `impl Config`, feature flags, genesis config |
| [xcm-developer](skills/xcm-developer/) | XCM configuration, barriers, asset transactors, location converters, cross-chain messaging |
| [substrate-reviewer](skills/substrate-reviewer/) | Systematic code review for FRAME pallets following Polkadot SDK conventions |
| [substrate-test-writer](skills/substrate-test-writer/) | Write pallet unit tests: mock runtimes, assertions, event checking, error testing |
| [emulated-test-writer](skills/emulated-test-writer/) | Cross-chain integration tests using the emulated test framework |
| [runtime-upgrader](skills/runtime-upgrader/) | Migrate deprecated patterns: Currency to Fungible, Reserve to Hold, Lock to Freeze |
| [substrate-debugger](skills/substrate-debugger/) | Debug common Substrate build errors, runtime issues, and FRAME macro problems |
| [chain-spec-builder](skills/chain-spec-builder/) | Create chain specs, genesis configs, zombienet configs for local and test networks |
| [pallet-developer](skills/pallet-developer/) | Scaffold and create FRAME pallets with proper structure |
| [migration-author](skills/migration-author/) | Write storage migrations (SteppedMigration and VersionedMigration) |
| [benchmark-weights](skills/benchmark-weights/) | Create benchmarks and generate weight files |
| [substrate-vulnerability-scanner](skills/substrate-vulnerability-scanner/) | Scan pallets for 7 critical vulnerability patterns |
| [prdoc-generator](skills/prdoc-generator/) | Generate prdoc YAML files for PRs |

## Installation

### Option 1: Clone and symlink into your project

```bash
git clone https://github.com/<your-username>/substrate-claude-skills.git

# Symlink all skills into your project's .claude/skills/
ln -s /path/to/substrate-claude-skills/skills/* /path/to/your-project/.claude/skills/
```

### Option 2: Copy specific skills

```bash
# Copy just the skills you need
cp -r substrate-claude-skills/skills/runtime-configurator /path/to/your-project/.claude/skills/
cp -r substrate-claude-skills/skills/xcm-developer /path/to/your-project/.claude/skills/
```

### Option 3: Use directly in the Polkadot SDK

```bash
# From within the polkadot-sdk repo
cp -r /path/to/substrate-claude-skills/skills/* .claude/skills/
```

## How Skills Work

Each skill has:
- `SKILL.md` — The main skill definition with patterns, examples, and checklists
- `resources/` — Detailed reference material the skill can consult

Claude Code automatically activates skills based on trigger conditions (e.g., working with XCM files triggers the xcm-developer skill).

## Contributing

PRs welcome! If you have patterns or conventions that should be encoded as skills, open an issue or submit a PR.

## License

Apache-2.0
