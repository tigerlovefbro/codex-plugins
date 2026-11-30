# 博途 V21 MCP 接入记录

2026-11-30，Windows 10，TIA Portal V21 + Openness，当前用户组与令牌均正常。

| MCP 名称 | 实装版本 | 实测 |
|---|---|---|
| tia-portal-v21 | TiaMcpServer 2.7.11.0，来自 peak-toolkits | 65 个 Lite 工具；Connect / GetState / Disconnect 成功 |
| xiaowen-tia-v21 | 小文老师 2.1.6 | 30 工具；tia_diagnose、tia_status、project_list、xiaowen_templates 成功 |
| siemens-docs | siemens-docs-mcp 0.2.0 | 4 工具；搜索 Openness / V21 得到 1100 条，实际读取 2 条结果 |
| tia-free-resources | @modelcontextprotocol/server-filesystem 2.4.1 | 服务提供 16 工具；Codex 仅启用 10 个读取/检索工具；成功读取官方技能 README |

## 本机目录

- `C:\Tools\TIA-MCP\portal-v21`：用户私有仓库 `peak-toolkits/deepseek-harness/sim-mcp/tia-mcp` 的完整交付包。
- `C:\Tools\TIA-MCP\xiaowen-v2.1.6`：本仓库 `packages/小文老师博途-20251101-v2.1.6.zip` 原样解压。
- `C:\Tools\TIA-MCP\siemens-docs\.venv`：Python 3.12.15 独立环境。
- `C:\Tools\TIA-MCP\resource-mcp`：npm 固定版本的标准 filesystem MCP。
- `C:\Tools\TIA-MCP\resources`：官方免费资料和入口清单。

## 免费资源

- https://github.com/siemens/tia-portal-ai-extensions ：官方 32 个 V21 Openness 技能资料，MIT。
- https://github.com/siemens/tia-portal-openness-code-snippets ：官方 V21 示例；源码适用其 LICENSE.md 中的 MIT 条款。
- https://github.com/Czarnak/siemens-docs-mcp ：MIT；直接查询 Siemens 官方文档。
- https://docs.tia.siemens.cloud/r/en-us/v21/tia-portal-openness-api-for-automation-of-engineering-workflows/
- https://github.com/bulaofen0036-coder/TIA_Portal_Openness_MCP ：用户主引擎上游。
- https://gitee.com/madi520/tia-21-mcp ：工控玩家小马 MIT 项目，V2.3.0；已下载为可检索资料，执行服务因需 Siemens 官方 scripting wheel 尚未安装。

## 恢复到另一台电脑

先安装 TIA V21 + Openness、Node.js 24、Python 3.11+，并恢复上述服务与资料目录。
本仓库的四个同名 JSON 保存传输定义；`tia-v21-bundle.toml` 保存完整 MCP 段，包含超时与资源读取工具白名单。
将 bundle 中的四个段合并到目标电脑 `%USERPROFILE%\.codex\config.toml`，已有同名段先替换，不要重复追加。
本机路径可能不同，必须改为目标电脑实际绝对路径。保存后在 Codex 设置的 MCP 页面重启服务，或重启 Codex。

仅使用通用 restore-mcp.ps1 会恢复启动命令，但该脚本当前不会恢复 enabled_tools 和超时；恢复后仍需合并 bundle。

## 验证范围

本次实际验证了 MCP 握手、工具目录、本机 V21 连接、状态、模板目录和官方资料读取。
未执行工程创建、PLC/HMI 编译或 PLC 下载。
两个执行器各自保持会话；一个工程任务使用同一个执行器完成。
