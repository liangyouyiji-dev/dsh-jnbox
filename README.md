# Jnbox for DeepSeek Harness

让 Harness 智能体通过 Jnbox 查找业务连接器、运行已授权的流程。你可以在 Jnbox 工作台核对运行结果。

Jnbox lets Harness agents find business connectors and run authorized workflows. Review the results in the Jnbox workbench.

## 安装与授权

1. 在 Jnbox 工作台切换到要授权的工作区，在个人访问令牌页创建专用于 Harness 的令牌，勾选 `mcp:tools` 并设置到期时间。 [令牌配置指南](https://liangyouyiji.com/help/mcp)
2. 在 Harness 的本地凭据中保存 `JNBOX_MCP_PAT`，值填写完整的 `pat_…` 令牌。Harness 的本地凭据文件为 `$DSH_HOME/.credentials.yaml`，默认是 `~/.dsh/.credentials.yaml`。编辑该文件时，在顶层 `refs:` 下添加 `JNBOX_MCP_PAT` 并保留原有条目。新建文件时使用 `version: 1`，在 macOS 或 Linux 上设置文件权限为 `600`。 [Harness 凭据文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/packages/credentials/credentials-local/README.zh.md)
3. 在 Harness 桌面端打开「插件」，选择安装插件，填写本项目 GitHub 地址并确认安装。也可以在配置了 `dsh` 命令的终端执行 `dsh plugin --profile desktop add github:liangyouyiji-dev/dsh-jnbox#v0.2.0`。
4. 开启一个新会话，发送「请用 Jnbox MCP 查找飞书连接器，返回名称和 ID，只查询目录」。在对话里展开工具调用核对返回值。该示例无需绑定飞书账号。

插件启用后通过 HTTPS 连接 `https://api.liangyouyiji.com/api/v1/mcp`。工具范围由 Jnbox 工作区、令牌权限及服务端的工具设置决定。遇到连接错误时，检查令牌工作区、`mcp:tools` 权限和到期时间。停用时可以在 Harness 关闭插件，并在 Jnbox 工作台撤销专用令牌。

## Setup

Create a dedicated Jnbox personal access token with `mcp:tools` for your chosen workspace, save it to your local Harness credentials as `JNBOX_MCP_PAT`, and install this repository from the Harness plugin page. Start a new session and ask the agent to find Feishu connectors through Jnbox MCP and return their names and IDs. This lookup requires no Feishu account. [Jnbox MCP guide](https://liangyouyiji.com/help/mcp)
