# OpenClaw 快速入门教程

本教程记录了如何快速搭建 OpenClaw 本地 AI 助手，并配置飞书、Notion 等常用功能。

## 环境要求

- macOS
- Node.js 18+
- Python 3.9+ (用于某些 skill)

## 快速安装

```bash
# 1. 安装 OpenClaw
npm install -g openclaw

# 2. 初始化
openclaw configure
```

## 所需 API 列表

| 服务 | 用途 | 申请地址 |
|------|------|----------|
| **MiniMax** | 默认 LLM 模型 | https://platform.minimax.io |
| **Qwen (DashScope)** | 备用 LLM / 论文分析 | https://dashscope.console.aliyun.com |
| **Brave Search** | 网络搜索 | https://brave.com/search/api/ |
| **Notion** | 知识库存储 | https://www.notion.so/my-integrations |
| **Feishu** | 飞书消息通道 | https://open.feishu.cn/app |

## 配置步骤

### 1. 配置模型 (MiniMax)

在 `~/.openclaw/openclaw.json` 中配置：

```json
{
  "auth": {
    "profiles": {
      "minimax:default": {
        "provider": "minimax",
        "mode": "api_key"
      }
    }
  },
  "models": {
    "providers": {
      "minimax": {
        "baseUrl": "https://api.minimax.io/anthropic",
        "api": "anthropic-messages"
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "minimax/MiniMax-M2.5"
      }
    }
  }
}
```

### 2. 配置飞书渠道

#### 2.1 创建飞书应用

1. 打开 [飞书开放平台](https://open.feishu.cn/app)
2. 创建企业自建应用
3. 获取 **App ID** 和 **App Secret**

#### 2.2 配置权限

在飞书后台添加以下权限：

```json
{
  "im:message",
  "im:message:send_as_bot",
  "im:chat.access_event.bot_p2p_chat:read"
}
```

#### 2.3 启用机器人能力

在「应用能力」-「Bot」中启用机器人能力。

#### 2.4 配置事件订阅

1. 选择「使用长连接接收事件」
2. 添加事件：`im.message.receive_v1`
3. 发布新版本

#### 2.5 配置 OpenClaw

```bash
# 添加飞书渠道
openclaw channels add
# 选择 Feishu，输入 App ID 和 App Secret
```

或者直接编辑配置：

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "accounts": {
        "main": {
          "appId": "你的AppID",
          "appSecret": "你的AppSecret"
        }
      }
    }
  }
}
```

### 3. 配置 Notion

#### 3.1 创建 Integration

1. 打开 https://www.notion.so/my-integrations
2. 创建新的 Integration
3. 获取 **API Key** (以 `ntn_` 开头)

#### 3.2 分享页面给 Integration

1. 在 Notion 中打开目标页面
2. 点击 `...` -> `Connect to` -> 选择你的 Integration

#### 3.3 配置 OpenClaw

```bash
# 方式一：环境变量
export NOTION_API_KEY="你的APIKey"

# 方式二：写入配置
```

### 4. 配置 Brave Search (可选)

```bash
export BRAVE_API_KEY="你的APIKey"
```

## 常用 Skills

OpenClaw 自带很多 skill，常用有：

| Skill | 用途 |
|-------|------|
| `notion` | 读写 Notion 页面/数据库 |
| `feishu_doc` | 飞书文档操作 |
| `feishu_wiki` | 飞书知识库操作 |
| `weather` | 天气查询 |
| `github` | GitHub 操作 (需要 `gh` CLI) |
| `discord` | Discord 消息 |
| `slack` | Slack 消息 |

### 安装额外 Skill

```bash
openclaw plugins install <skill-name>
# 例如
openclaw plugins install @openclaw/github
```

## 写代码相关工具

### 安装 GitHub CLI

```bash
brew install gh
gh auth login
```

### 安装 Claude Code

```bash
npm install -g @anthropic-ai/claude-code

# 配置代理 (如需要)
export HTTP_PROXY=http://127.0.0.1:7897
export HTTPS_PROXY=http://127.0.0.1:7897
```

### 使用 Claude 写代码

```bash
# 在项目目录中
claude

# 或者直接执行命令
claude --print "帮我写一个 hello world"
```

## 常用命令

```bash
# 启动网关
openclaw gateway

# 查看状态
openclaw status

# 查看日志
openclaw logs --follow

# 停止网关
openclaw gateway stop

# 重启网关
openclaw gateway restart
```

## 本项目使用的配置

本教程的配套配置见 [openclaw.json](./openclaw.json)。

## 参考资料

- [OpenClaw 官方文档](https://docs.openclaw.ai)
- [飞书渠道配置](https://docs.openclaw.ai/channels/feishu)
- [Notion API 文档](https://developers.notion.com)
