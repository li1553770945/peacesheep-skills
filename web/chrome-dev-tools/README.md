# chrome-dev-tools skill

欢迎使用 `chrome-dev-tools` skill。本文档帮助你快速完成安装、验证与排障；`SKILL.md` 则用于指导 AI 按步骤执行。

## 先说结论

`chrome-devtools` skill **必须依赖 MCP server**。  
只安装 skill 文件，不注册 `chrome-devtools-mcp`，AI 无法获得浏览器工具能力。

## 安装步骤（Cursor / Codex 场景）

1. 把本目录下的 `SKILL.md` 安装到本地 skills 目录（例如 `~/.codex/skills/chrome-devtools/SKILL.md`）。
2. 在 MCP 客户端配置里注册 `chrome-devtools` server（示例见下）。**注意该操作AI可能无法自动完成**。
3. 重启 Cursor 或新建 Agent 会话。
4. 让 AI 执行最小验证：打开页面并截图。

## MCP 配置示例

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--isolated"
      ]
    }
  }
}
```

可选参数：
- `--headless`：无 UI 运行
- `--browser-url=http://127.0.0.1:9222`：连接已启动的 Chrome 调试实例
- `--no-usage-statistics`：关闭使用统计

## 一步到位测试口令（给 AI）

你可以直接对 AI 说：

```text
参考 @web/chrome-dev-tools/SKILL.md 安装并验证这个 skill。
先检查并补齐 MCP 配置，再重启会话后打开 http://localhost:5173 并截图。
```

## 常见问题

### 1) 为什么 AI 说“skill 已安装”但还是不能截图？

通常是因为只安装了 `SKILL.md`，没有配置 `mcpServers`。  
skill 是“说明书”，MCP server 才是“工具提供者”。
