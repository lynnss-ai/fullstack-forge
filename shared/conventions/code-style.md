# 代码风格

通用代码风格约定，跨语言。各语言细节遵循该语言官方风格指南。

## 通用原则

- **可读性 > 简洁性**：宁可多写两行也别写"看不懂的一行"
- **一致性 > 个人偏好**：跟着项目走
- **早返回（Early Return）**：减少嵌套
- **小函数**：单一职责，< 50 行优先
- **避免魔法数字 / 字符串**：用常量
- **注释写"为什么"，不写"是什么"**

## 缩进 / 格式
- 用工具自动格式化（Prettier / Black / gofmt / dotnet format）
- 一切交给工具，不手动对齐
- lockfile / 格式化结果必须提交

## 命名
见 `naming.md`

## 错误处理
- 不吞异常（catch 之后至少 log）
- 错误信息要可定位（带上下文）
- 用类型化错误（自定义异常 / Result 类型）而非字符串

## 注释
- 公共 API 必须有注释（JSDoc / docstring / XML doc）
- 复杂算法说清楚思路
- TODO 必须带名字和日期：`// TODO(louisarv 2026-04-07): ...`
- 删除"显然"的注释（`// 加 1`）

## Import / Using 顺序
1. 标准库 / 内置
2. 第三方库
3. 项目内部（按距离从远到近）
4. 类型 import（如 TS）

不同组之间空一行。

## 函数
- 参数 ≤ 4 个，多了用对象 / struct
- 不要修改参数（特别是引用类型）
- 返回值类型清晰
- 副作用要明显（命名上能看出来）

## 文件
- 一个文件一个主要导出（组件 / 类）
- 文件长度 < 300 行优先
- 顺序：imports → types → constants → main → helpers → exports

## 测试
- 测试名描述行为：`it('should return null when user not found')`
- AAA 模式：Arrange / Act / Assert
- 每个 test 只测一件事
- 不要在测试里复用 mock 状态

## 工具链推荐
| 语言 | 格式化 | Lint | 类型检查 |
|---|---|---|---|
| JS/TS | Prettier | ESLint | TypeScript / tsc |
| Python | Black / Ruff format | Ruff | mypy / pyright |
| Go | gofmt | golangci-lint | (内置) |
| .NET | dotnet format | Roslyn analyzers | (内置) |
| Rust | rustfmt | clippy | (内置) |
