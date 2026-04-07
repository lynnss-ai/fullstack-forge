# Git Commit 规范

采用 [Conventional Commits](https://www.conventionalcommits.org/)。

## 格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

## Type
| Type | 用途 |
|---|---|
| `feat` | 新功能 |
| `fix` | 修 bug |
| `docs` | 文档 |
| `style` | 格式（不影响代码运行） |
| `refactor` | 重构（既不是新功能也不是修 bug） |
| `perf` | 性能优化 |
| `test` | 测试 |
| `build` | 构建系统 / 外部依赖 |
| `ci` | CI 配置 |
| `chore` | 杂项 |
| `revert` | 回滚 |

## Scope（可选）
模块名 / 文件名 / 功能区，如 `auth`、`user`、`api`、`ui`

## Subject
- 用动词开头，现在时
- 首字母小写
- 末尾不加句号
- 不超过 50 字符

## Body（可选）
- 解释**为什么**而不是**是什么**
- 一行不超过 72 字符

## Footer（可选）
- `BREAKING CHANGE: xxx` — 不兼容变更
- `Closes #123` — 关联 issue

## 示例

### 好
```
feat(auth): add JWT refresh token endpoint

Refresh tokens are now issued alongside access tokens
and can be used to get a new access token without re-login.

Closes #234
```

```
fix(user-list): handle empty pagination response
```

```
refactor(api): extract error handler into middleware
```

### 不好
```
update                   ← 没说改了啥
fix bug                  ← 太笼统
Added new feature.       ← 大写、过去时、句号
WIP                      ← 不要提交 WIP
```

## 分支与 commit 关系
- 一个 PR 可以有多个 commit，每个 commit 表达一个**原子变更**
- 合并时建议 squash，让 main 分支保持线性
