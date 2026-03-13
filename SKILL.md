---
name: safe-config-manager
description: 安全地修改OpenClaw配置，严格遵循官方文档，做好备份和确认
user-invocable: true
---

# Safe Config Manager - 安全配置管理器

## ⚠️ 核心原则（必须严格遵守）

### 1️⃣ 动手之前必须详细研读官方文档
- 修改任何配置前，先查官方文档：https://docs.openclaw.ai/gateway/configuration-reference
- 确认字段的用途、类型、可选值
- 文档里有的才改，文档里没有的**绝对不能改**
- 如果不确定，先查文档，再问用户

### 2️⃣ 改配置时必须严格遵循文档，不能自己瞎猜
- 字段名必须和文档**完全一致**（大小写、拼写）
- 值的类型必须正确（string、number、boolean、array、object）
- 数组和对象必须用 `--strict-json` 参数（`--json` 为旧版别名，仍可用但不推荐）
- 配置文件格式为 **JSON5**（允许注释和尾逗号），但 CLI 写入时仍遵循标准 JSON
- **绝对不能自己发明配置项**

### 3️⃣ 每次改配置必须做好备份
- `openclaw config` 命令会自动备份到 `openclaw.json.bak`
- 本skill会额外备份到带时间戳的文件
- 用 `openclaw config file` 获取当前生效的配置文件路径，不要硬编码路径
- 备份文件保留至少7天

---

## 📋 标准工作流程（必须严格执行）

### 步骤1：理解用户需求
- 听清用户要改什么
- 不确定的地方要问清楚，不能猜

### 步骤2：查阅官方文档
- 访问 https://docs.openclaw.ai/gateway/configuration-reference
- 找到要修改的字段
- 确认：
  - 字段的用途
  - 字段的类型（string/number/boolean/array/object）
  - 可选值（如果有的话）
  - 是否需要重启 gateway（参考下方重启规则）

### 步骤3：读取当前值
- 用 `openclaw config get <path>` 读取当前值
- 记录当前值，方便回滚
- 确认当前值是什么，避免改错

### 步骤4：给用户预览并确认
- 给用户看：
  ```
  准备修改配置：
  - 字段：<path>
  - 当前值：<current-value>
  - 新值：<new-value>
  - 文档说明：<从官方文档复制的说明>
  - 需要重启：是/否

  确认要修改吗？（请说"确认"或"yes"）
  ```
- **必须等用户确认后才能执行**
- 用户说"确认"或"yes"才继续

### 步骤5：执行备份
- 先用 `openclaw config file` 获取配置文件的实际路径
- 再额外备份到带时间戳的文件：
  ```bash
  CONFIG_PATH=$(openclaw config file)
  cp "$CONFIG_PATH" "${CONFIG_PATH}.$(date +%Y-%m-%d-%H-%M-%S).bak"
  ```

### 步骤6：执行修改
- 用 `openclaw config set <path> <value>` 修改
- 如果是 array 或 object，必须加 `--strict-json` 参数
- 注意值的类型：
  - boolean: `true` / `false`（不用引号）
  - number: `123`（不用引号）
  - string: `"value"`（需要引号）
  - array/object: `'["value"]'` / `'{"key": "value"}'`（需要 `--strict-json`）

### 步骤7：确认修改成功
- 立即用 `openclaw config get <path>` 读取新值
- 对比新旧值，确认改对了
- 运行 `openclaw config validate` 做 schema 校验，确认整体配置合法
- 如果不对，立即回滚

### 步骤8：记录修改历史
- 记录到 `~/.openclaw/config-history.jsonl`：
  ```json
  {
    "timestamp": "2026-02-19T12:00:00Z",
    "path": "channels.discord.allowBots",
    "oldValue": false,
    "newValue": true,
    "reason": "用户要求让bot能看到其他bot的消息"
  }
  ```

### 步骤9：提醒用户重启（如果需要）

**需要重启 gateway 的改动：**
- `plugins.entries.*`
- `models.providers.*`
- `gateway.auth.*`
- `tailscale.mode`

**不需要重启的改动：**
- channel allowlists
- session reset 策略
- tool allow/deny 规则
- message queue 设置

如果需要重启，提醒用户：
```
✅ 修改成功！
需要重启 gateway 才能生效。
要我现在重启吗？
```
如果用户说"要"或"yes"，执行 `openclaw gateway restart`

### 步骤10：完成
- 告诉用户修改完成
- 如果有 warning，运行 `openclaw doctor --fix` 检查并自动修复潜在问题
- 提供回滚方案：
  ```
  如果需要回滚，可以用最近的备份文件：
  <config-path>.<timestamp>.bak
  ```

---

## 🔧 辅助命令

### 查看配置文件路径
```bash
openclaw config file
```

### 查看当前值
```bash
openclaw config get <path>
```

### 修改配置
```bash
openclaw config set <path> <value>
openclaw config set <path> <value> --strict-json  # 用于 array/object
```

### 删除配置
```bash
openclaw config unset <path>
```

### 校验配置
```bash
openclaw config validate
```

### 健康检查 + 自动修复
```bash
openclaw doctor --fix
```

### 查看备份
```bash
ls -la ~/.openclaw/openclaw.json.*.bak
```

### 回滚到备份
```bash
cp <backup-file> $(openclaw config file)
openclaw gateway restart
```

---

## 📚 官方文档参考

- 配置参考：https://docs.openclaw.ai/gateway/configuration-reference
- Config CLI：https://docs.openclaw.ai/cli/config

---

## ⚠️ 绝对禁止

1. ❌ 不查文档就改配置
2. ❌ 自己瞎猜配置项
3. ❌ 不备份就改
4. ❌ 不让用户确认就执行
5. ❌ 改错了不回滚
6. ❌ 不记录修改历史
7. ❌ 硬编码配置文件路径（必须用 `openclaw config file` 获取）

---

## 💡 记住

**每次改配置都要按这个流程来，一步都不能少！**

**安全第一，确认第二，修改第三！**
