# Console Native Tools 补丁维护说明

> 更新时间：2026-07-05  
> 本地工作区：`A:\GitHubclone\grok2api`  
> 当前分支：`restore-console-native-tools`

## 当前代码状态

本分支基于官方最新 `main` 增加 Console native tools 恢复补丁。

| 项目 | 值 |
|---|---|
| 官方最新基线 | `152ea2b fix: SQLite WAL 模式在 NFS/特殊 Docker 挂载时静默 fallback，修复 issue #31` |
| 补丁提交 | `8fcc41f Revert "修复测试"` |
| 分支名 | `restore-console-native-tools` |
| 对应服务器测试线 | `/root/github/grok2api-native` / `grok2api-native.service` / port `8001` |

## 为什么需要这个补丁

PR #24 曾经实现 Console 原生工具调用：

- Chat Completions 返回标准 `tool_calls`
- Responses API 返回标准 `function_call`
- `tools` / `tool_choice` 透传到 console.x.ai
- 支持多轮工具调用上下文
- 过滤 Grok/xAI 内置 server-side tools，避免误暴露给客户端

但后续提交：

```text
5166814 修复测试
```

删除/回退了 PR #24 的核心实现和测试。本分支通过：

```bash
git revert --no-edit 5166814
```

在最新 main 基础上恢复这些能力。

## 已恢复的关键实现

关键文件：

```text
app/dataplane/reverse/protocol/xai_console_chat.py
app/products/openai/console_chat.py
app/products/openai/console_responses.py
app/products/openai/responses.py
app/products/openai/schemas.py
tests/test_console_stream_adapter.py
```

关键能力标记：

```text
build_console_payload(..., tools, tool_choice)
client_function_tool_names(...)
ConsoleStreamAdapter.function_call_items
ConsoleStreamAdapter.parsed_tool_calls
console_chat.py 输出 tool_calls
console_responses.py 输出 function_call
```

## 测试结果

Windows 本地使用：

```text
C:\ProgramData\miniconda3\python.exe
```

运行：

```bash
python -m unittest discover -s tests -p "test_console_stream_adapter.py"
```

结果：

```text
Ran 20 tests
OK
```

服务器 `/root/github/grok2api-native` 也已运行同一测试：

```bash
/root/.local/bin/uv run python -m unittest tests.test_console_stream_adapter
```

结果：

```text
Ran 20 tests
OK
```

## 实机验证结果

服务器新服务：

```text
http://10.10.10.20:8001
```

模型：

```text
grok-build-console
```

### Chat Completions

`POST /v1/chat/completions` 带 `tools` 和 `tool_choice=required`，成功返回：

```json
{
  "message": {
    "role": "assistant",
    "content": null,
    "tool_calls": [
      {
        "type": "function",
        "function": {
          "name": "bash",
          "arguments": "{\"command\":\"echo AGENT_CLI_TEST\"}"
        }
      }
    ]
  },
  "finish_reason": "tool_calls"
}
```

### Responses API

`POST /v1/responses` 带 `tools` 和 `tool_choice=required`，成功返回：

```json
{
  "output": [
    {
      "type": "function_call",
      "name": "bash",
      "arguments": "{\"command\":\"echo AGENT_CLI_TEST\"}",
      "status": "completed"
    }
  ]
}
```

## 运维注意事项

1. `main` 分支保持官方最新，不包含本补丁。
2. `restore-console-native-tools` 分支包含本补丁。
3. 后续同步 upstream 时，如果再次修改 Console 相关文件，需要重点检查 native tools 是否仍然存在。
4. 不要误删 `tests/test_console_stream_adapter.py`，它是本补丁的回归测试。
5. 线上切流前，先在 Sub2API 中新增测试渠道：

```text
Base URL: http://127.0.0.1:8001/v1
```

验证稳定后再考虑把正式 Grok Console 渠道从 `8000` 切到 `8001`。
