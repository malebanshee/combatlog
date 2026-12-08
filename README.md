# combatlog.dev（中文版）

[English](README.en.md) | 简体中文

> 本仓库是 [thevinter/combatlog](https://github.com/thevinter/combatlog) 的中文化 fork，界面、进度提示和命令行输出均已翻译为简体中文，功能与上游一致。

一个注重隐私的战斗日志上传工具，支持所有 RPGLogs 系列网站。无遥测、无统计分析、无广告。

支持的网站：

- [WarcraftLogs](https://www.warcraftlogs.com)（魔兽世界正式服）
  - 本中文版额外加入了魔兽世界各版本的 WCL 站点：怀旧服（classic）、周年服（fresh）、探索赛季（sod）、经典旧世（vanilla）、时光服（cn.titan）、无限服（forever）。这些是本 fork 新增的，尚在测试中
- [FFLogs](https://www.fflogs.com/)（最终幻想14）
- [ESOLogs](https://www.esologs.com/)（上古卷轴OL）
- [SWTORLogs](https://www.swtorlogs.com/)（星球大战：旧共和国）
- [FellowshipLogs](https://www.fellowshiplogs.com/)

## 桌面应用

如果你只是想从自己的电脑上传日志，这是最简单的方式。

在 [Releases](../../releases) 页面下载对应系统的安装包：

- **Windows** — `.msi` 或 `.exe` 安装程序
- **Linux** — `.deb`、`.rpm` 或 `.AppImage`

账号凭据只保存在你本机的本地存储中。

## 网页版（自行部署）

**环境要求：** Docker + Docker Compose。

```bash
git clone <你的 fork 地址>
cd combatlog
docker compose -f docker-compose.local.yml up --build
```

然后打开 [http://localhost:5050](http://localhost:5050)。

## 命令行

**环境要求：**

- Python 3.10+
- Node.js 18+
- `curl_cffi`（`pip install curl_cffi`）

**用法：**

```bash
python3 wcl-upload.py WoWCombatLog-041225_203000.txt \
  --email you@example.com \
  --password yourpass
```

**参数：**

| 参数           | 默认值     | 说明                                                                          |
| -------------- | ---------- | ----------------------------------------------------------------------------- |
| `--email`      | _（必填）_ | 账号邮箱                                                                      |
| `--password`   | _（必填）_ | 账号密码                                                                      |
| `--game`       | `warcraft` | `warcraft`（正式服）、`classic`、`fresh`、`sod`、`vanilla`、`titan`、`forever`、`ff`、`eso`、`swtor` 或 `fellowship` |
| `--region`     | `2`        | 魔兽世界：1=美服，2=欧服，3=韩服，4=台服，5=国服。其他游戏可能有各自的代码（通常 1=北美，2=欧洲） |
| `--visibility` | `2`        | 0=公开，1=私密，2=不公开列出                                                  |
| `--guild-id`   | _无_       | 报告要关联的公会 ID                                                           |

## 从源码构建桌面应用

如果你想自己构建而不是下载发布版：

```bash
cd app
bash scripts/prepare-sidecar.sh            # 为当前系统下载 Node sidecar
cargo tauri icon src-tauri/icons/icon.png  # 仅首次需要
cargo tauri build
```

需要 Rust（stable），在 Linux 上还需要常见的 webkit2gtk 开发包。
