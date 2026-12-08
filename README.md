# .codex

项目级 Codex 规则配置仓库。仓库根目录对应业务项目的 `.codex/`，推荐以 Git 子模块安装。

## 安装

```bash
git submodule add git@github.com:jiangbyte/.codex.git .codex
git submodule update --init --recursive
```

安装后无需在业务项目根目录另建 `AGENTS.md`。Codex 加载 `.codex/config.toml` 后，会按其中的 `developer_instructions` 读取 `.codex/rules/instructions.md`。

## 更新

```bash
git submodule update --remote --merge .codex
git add .codex
git commit -m "Bump .codex submodule"
```

## 维护

- `config.toml`：Codex 项目级配置。
- `rules/instructions.md`：跨项目通用工程规则。
- 规则中不得写死机器路径、仓库名或特定业务项目。
