---
name: chrome-devtools
description: '基于 Chrome DevTools MCP 的专家级浏览器自动化、调试与性能分析能力。适用于网页交互、截图、网络流量排查与性能剖析。'
license: MIT
---

# Chrome DevTools Agent

## 概览

这是一个用于控制与检查实时 Chrome 浏览器的专业技能。该技能依托 `chrome-devtools` MCP 服务，可覆盖从基础页面导航到复杂性能分析的完整浏览器工作流。

## 前置要求（必须）

**本 skill 不能脱离 MCP server 单独工作。**

仅把本 `SKILL.md` 放到 skills 目录，不会自动获得 `new_page`、`take_screenshot` 等工具。  
必须先在 MCP 客户端里注册 `chrome-devtools-mcp`，重启会话后工具才会可用。

## AI 执行规范（用于一键安装）

当用户说“参考这个 skill 安装并使用 chrome-devtools”时，AI 必须按以下顺序执行：

1. 检查本地 MCP 配置是否已注册 `chrome-devtools`。
2. 若未注册，按本文件示例写入配置（`command: npx` + `chrome-devtools-mcp@latest`）。
3. 提示用户重启 Cursor/Agent 会话以加载 MCP 工具。
4. 重启后执行最小验证：`list_pages` 或 `new_page("about:blank")`。
5. 再执行用户请求（如打开 URL、截图、抓日志、分析性能）。

如果你安装mcp失败，或者安装后仍然无法找到chrome-devtools这个mcpserver，请直接告诉需要人工查看，并且要求人工安装mcpserver。

cursor安装mcpserver的方法为，点开设置-左侧找到`Tools & MCP`，点击"New MCP Server(Add a Custom MCP Server)"，这将会打开一个json文件，要求人工把下面的json配置粘贴到该json文件中即可。安装成功后设置中会出现这个mcpserver。其他软件需要人工探索一下如何安装mcpserver。

若第 1-4 步未完成，AI 不应伪装为已调用 devtools 工具。

### 失败处理（强约束）

当缺少 MCP 配置、会话未重启或工具不可见时，AI 必须：

1. 明确说明当前无法调用 `chrome-devtools` 工具的原因。
2. 输出可执行修复步骤（配置项、重启动作、验证命令）。
3. 停止执行依赖 devtools 工具的后续步骤，等待用户完成修复。
4. 禁止使用其他替代方案（如 Playwright、Selenium）冒充本 skill 执行结果，除非用户明确授权改用替代方案。

### 推荐安装口令（给用户复制）

```text
参考 @web/chrome-dev-tools/SKILL.md 安装并验证 chrome-devtools skill。
请先检查并补齐 MCP 配置；若未配置请直接写入。
完成后提醒我重启会话；重启后先做最小验证（new_page + take_snapshot + take_screenshot），再执行我的业务请求。
```

## 安装与配置（MCP）

使用本技能前，请先在你的 MCP 客户端中安装并配置 `chrome-devtools-mcp` 服务器。

### 1. 基础配置（推荐）

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

说明：
- `chrome-devtools-mcp@latest` 可确保你始终使用最新版本。
- 首次调用相关工具时，服务会按需连接/启动浏览器会话。

### Windows / Cursor 常见位置

- 用户设置文件：`%APPDATA%\Cursor\User\settings.json`
- 若使用项目级 MCP 配置，也可写在项目的 `.cursor` 相关配置文件中（以你的客户端实现为准）。
- 修改 MCP 配置后，需要重启 Cursor 或新建 Agent 会话。

### 2. 常用可选参数

- `--headless`：无界面运行，适合 CI 或后台任务。
- `--isolated`：使用临时用户目录，降低会话污染风险。
- `--browser-url=http://127.0.0.1:9222`：连接到已运行的 Chrome 调试实例。
- `--no-usage-statistics`：关闭使用统计上报。

示例：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--headless",
        "--isolated"
      ]
    }
  }
}
```

### 3. 参考文档

- 官方仓库与完整参数说明：<https://github.com/ChromeDevTools/chrome-devtools-mcp>

## 快速验证（安装后）

建议先跑一个最小闭环，确保工具可用：

```markdown
1. `new_page` 打开 `about:blank` 或目标站点。
2. `take_snapshot` 获取可访问性树。
3. `take_screenshot` 导出截图。
```

若这 3 步任一步失败，优先检查：
- MCP 配置是否生效（是否已重启会话）
- `npx -y chrome-devtools-mcp@latest --help` 是否可执行
- 是否需要添加 `--isolated` 或 `--browser-url=http://127.0.0.1:9222`

## 适用场景

当你需要以下能力时使用本技能：

- **浏览器自动化**：页面跳转、点击元素、表单填写、对话框处理。
- **可视化检查**：页面截图或文本快照采集。
- **问题调试**：查看控制台日志、执行页面上下文 JavaScript、分析网络请求。
- **性能分析**：采集并分析性能追踪数据，定位瓶颈与 Core Web Vitals 问题。
- **环境模拟**：调整视口尺寸，或模拟网络/CPU 条件。

## 工具分类

### 1. 导航与页面管理

- `new_page`：打开新标签页/页面。
- `navigate_page`：跳转 URL、刷新页面或前进后退。
- `select_page`：在多个页面上下文中切换。
- `list_pages`：查看当前所有页面及其 ID。
- `close_page`：关闭指定页面。
- `wait_for`：等待页面出现指定文本。

### 2. 输入与交互

- `click`：点击元素（需使用快照中的 `uid`）。
- `fill` / `fill_form`：输入文本或批量填写多个字段。
- `hover`：鼠标悬停到目标元素。
- `press_key`：发送键盘按键或快捷键（例如 `Enter`、`Control+C`）。
- `drag`：执行拖拽操作。
- `handle_dialog`：接受或取消浏览器弹窗/提示框。
- `upload_file`：通过文件输入框上传文件。

### 3. 调试与检查

- `take_snapshot`：获取文本版可访问性树（用于定位元素最稳定）。
- `take_screenshot`：截取页面或元素可视图像。
- `list_console_messages` / `get_console_message`：查看页面控制台输出。
- `evaluate_script`：在页面上下文中执行自定义 JavaScript。
- `list_network_requests` / `get_network_request`：分析网络请求与详情。

### 4. 仿真与性能

- `resize_page`：调整页面视口大小。
- `emulate`：模拟 CPU/网络限速或地理位置等环境。
- `performance_start_trace`：开始记录性能追踪。
- `performance_stop_trace`：停止记录并保存追踪结果。
- `performance_analyze_insight`：基于追踪数据输出性能洞察。

## 工作流模式

### 模式 A：元素定位（优先快照）

定位元素时优先使用 `take_snapshot`，而不是 `take_screenshot`。因为交互类工具通常依赖快照中的 `uid`。

```markdown
1. 先调用 `take_snapshot` 获取当前页面结构。
2. 在快照中定位目标元素的 `uid`。
3. 使用 `click(uid=...)` 或 `fill(uid=..., value=...)` 执行交互。
```

### 模式 B：故障排查

当页面异常时，需同时检查控制台与网络请求。

```markdown
1. `list_console_messages` 查看 JavaScript 报错。
2. `list_network_requests` 查找失败的资源请求（4xx/5xx）。
3. `evaluate_script` 验证关键 DOM 值或全局变量状态。
```

### 模式 C：性能剖析

用于定位页面加载慢或交互卡顿问题。

```markdown
1. `performance_start_trace(reload=true, autoStop=true)`
2. 等待页面加载及追踪完成。
3. `performance_analyze_insight` 分析 LCP、布局偏移等问题。
```

## 最佳实践

- **上下文确认**：若不确定当前标签页，先执行 `list_pages` 并用 `select_page` 选中目标页面。
- **快照时效性**：导航或 DOM 大变化后重新 `take_snapshot`，避免旧 `uid` 失效。
- **超时控制**：为 `wait_for` 设置合理超时，避免慢页面导致任务长期阻塞。
- **截图策略**：`take_screenshot` 适合视觉确认，逻辑定位优先依赖 `take_snapshot`。
