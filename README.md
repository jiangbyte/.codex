# .codex

项目级 Codex 规则配置仓库。仓库根目录对应业务项目的 `.codex/`，推荐以 Git 子模块安装。

## 新项目安装

```bash
git submodule add git@github.com:jiangbyte/.codex.git .codex
```

HTTPS：

```bash
git submodule add https://github.com/jiangbyte/.codex.git .codex
```

安装后无需在业务项目根目录另建 `AGENTS.md`。Codex 加载 `.codex/config.toml` 后，会按其中的 `developer_instructions` 读取规则。

## 已有项目拉取

```bash
git submodule update --init --recursive .codex
```

## 规则结构

```text
.codex/
├── config.toml
└── rules/
    ├── instructions.md
    ├── core/
    ├── backend/
    ├── frontend/
    └── security/
```

## 更新

```bash
git submodule update --remote --merge .codex
```

父仓库是否提交 `.gitmodules` 和子模块指针，按各项目自己的 Git 工作流处理。

## 维护

- `config.toml`：Codex 项目级配置。
- `rules/instructions.md`：规则总览与选用原则。
- `rules/core/`：注释与改动纪律，始终应用。
- `rules/backend/`：API、数据库、异常与写安全，始终应用。
- `rules/frontend/`：TypeScript、Vue、React，始终应用。
- `rules/security/`：安全规则，按任务读取。
- 规则中不得写死机器路径、仓库名或特定业务项目。
