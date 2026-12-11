# Python Hot Patch

<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Python Hot Patch">
</p>

<p align="center">
  <img alt="Codex" src="https://img.shields.io/badge/Codex-compatible-111827?style=flat-square">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-compatible-d97706?style=flat-square">
  <img alt="CPython" src="https://img.shields.io/badge/CPython-live%20patch-3776ab?style=flat-square">
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README_zh.md">简体中文</a>
</p>

A skill for Codex and Claude Code. Use it when restarting a running CPython process would lose state you need and the fix is small enough to make in place. For example, you can raise a concurrency limit without dropping the tasks already waiting for a slot.

## Installation

Clone this repository and replace `/path/to/python-hot-patch-skill` with the full path to your checkout. Run the commands for the client you use.

```bash
git clone https://github.com/wenxueru/python-hot-patch-skill.git
```

**Codex**

```bash
mkdir -p ~/.agents/skills
ln -s "/path/to/python-hot-patch-skill" ~/.agents/skills/python-hot-patch
```

Use `$python-hot-patch` in a Codex chat.

**Claude Code**

```bash
mkdir -p ~/.claude/skills
ln -s "/path/to/python-hot-patch-skill" ~/.claude/skills/python-hot-patch
```

Use `/python-hot-patch` in Claude Code.

## Example request

> Check whether we can raise the asyncio concurrency limit for PID 12345 from 8 to 12. Use the python-hot-patch skill. Inspect the running process and tell me how you'll verify the change. Ask me for approval just before you attach a debugger or submit the patch.

## How it works

1. **Check the running process.** Confirm the PID, CPython version, and current value. Use the application's own controls if they can make the change, or restart if you can afford to lose the current state.
2. **Prepare and submit once.** Agree on how to verify the fix and get explicit approval just before attaching a debugger or submitting the patch. CPython 3.14 and later can use [`sys.remote_exec`](https://docs.python.org/3.14/library/sys.html#sys.remote_exec) when enabled. Earlier versions require a debugger workflow approved for the environment.
3. **Verify the fix before updating the source.** The patch writes a completion marker after it runs. Keep one submission in flight while the outcome is unknown. Check that the application behaves as expected, then update the source or configuration so the fix survives a restart.

See [`SKILL.md`](./SKILL.md) for the full procedure and its [semaphore example](./SKILL.md#async-semaphore-changes).

## Maintenance

Run `quick_validate.py` from Codex's `skill-creator` after editing `SKILL.md`. Keep process dumps, credentials, temporary shared libraries, and completion markers with sensitive data out of Git.

## License

[Apache License 2.0](LICENSE) · [Copyright notice](NOTICE)
