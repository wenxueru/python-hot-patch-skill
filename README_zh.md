# Python Hot Patch

<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Python Hot Patch 标志">
</p>

<p align="center">
  <img alt="Codex" src="https://img.shields.io/badge/Codex-compatible-111827?style=flat-square">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-compatible-d97706?style=flat-square">
  <img alt="CPython" src="https://img.shields.io/badge/CPython-live%20patch-3776ab?style=flat-square">
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README_zh.md">简体中文</a>
</p>

这是一个给 Codex 和 Claude Code 用的 Python 热修补技能。比如，正在跑的任务需要提高并发上限，但一重启，排队中的任务就没了。如果只需改动现有的 Python 对象或方法，就可以先看看能否在进程里直接改。

## 安装

先克隆仓库，再把下面的 `/path/to/python-hot-patch-skill` 换成仓库在本机的完整路径。按你用的工具选一组命令即可。

```bash
git clone https://github.com/wenxueru/python-hot-patch-skill.git
```

**Codex**

```bash
mkdir -p ~/.agents/skills
ln -s "/path/to/python-hot-patch-skill" ~/.agents/skills/python-hot-patch
```

在 Codex 对话里输入 `$python-hot-patch`。

**Claude Code**

```bash
mkdir -p ~/.claude/skills
ln -s "/path/to/python-hot-patch-skill" ~/.claude/skills/python-hot-patch
```

在 Claude Code 里输入 `/python-hot-patch`。

## 可以这样问

> 用 python-hot-patch 帮我看看，能不能把 PID 12345 的 asyncio 并发上限从 8 提到 12。先检查进程，再告诉我怎么判断改动生效。要连接调试器或提交补丁时，先问我一声。

## 补丁怎么生效

1. **先看能不能用常规办法。** 核对 PID、CPython 版本和当前值。能用应用自带的控制接口就用它。如果当前状态可以丢掉，也可以重启。
2. **确认后只提交一次。** 先定好验收办法，实际连接调试器或提交补丁前再征得同意。CPython 3.14 起提供 [`sys.remote_exec`](https://docs.python.org/3.14/library/sys.html#sys.remote_exec)，启用后才能用。更早的版本需要环境允许的调试手段。
3. **等执行完，再看应用表现。** 补丁执行后会留下完成标记。结果没确定前别再提交。确认应用正常、改动确实生效后，把修复补到源码或配置里，下次重启也能用。

具体操作见 [`SKILL.md`](./SKILL.md)，其中有[用信号量调整并发上限的例子](./SKILL.md#async-semaphore-changes)。

## 维护

修改 `SKILL.md` 后，用 Codex 的 `skill-creator` 提供的 `quick_validate.py` 检查格式。进程转储、凭证、临时动态库和含敏感数据的完成标记都别提交到 Git。

## 许可证

[Apache License 2.0](LICENSE) · [版权声明](NOTICE)
