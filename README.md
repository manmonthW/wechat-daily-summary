# wechat-daily-summary

> 把一个微信群一段时间的对话，做成杂志风的「故事化群报」HTML + PNG 长图。
> 不是会议纪要，是一篇短篇报道。

一个 Claude Code Skill，用 Spotify Wrapped / 网易云年报那种「故事化年报」的范式，给你的微信群每天/每周/每月做一份能截图发朋友圈的杂志风内容产品。

---

## 快速开始

### 1. 安装 vchat CLI（微信数据查询工具）

```bash
git clone https://github.com/Larkin0302/vantasma-toolkit.git
cd vantasma-toolkit/cli/vchat
bash install.sh
pip3 install cryptography zstandard
```

### 2. 解密微信数据库

**Windows（新版微信 Weixin.exe / WeChatAppEx.exe）：**

```bash
git clone https://github.com/ylytdeng/wechat-decrypt.git
cd wechat-decrypt
pip3 install pycryptodome zstandard
python find_all_keys_windows.py   # 提取密钥（需微信运行中）
python decrypt_db.py              # 解密所有 db
```

解密产物放到 `~/.vchat/data/decrypted/` 后，vchat 即可正常工作。

**macOS：**

```bash
sudo vchat setup   # 自动 codesign + 内存扫描 + 解密
```

### 3. 验证

```bash
vchat doctor    # 检查数据完整性
vchat ls 10     # 看最近 10 个会话
```

### 4. 安装本 Skill

```bash
cp -r . ~/.claude/skills/group-daily
```

重启 Claude Code，说「给 XX 群做群日报」即可触发。

---

## 已知问题与解决方案

### Windows 新版微信适配

| 问题 | 原因 | 解决方案 |
|---|---|---|
| vchat/PyWxDump 报「WeChat No Run」 | 新版微信进程名是 `Weixin.exe` + `WeChatAppEx.exe`，不是旧版 `WeChat.exe` | 使用 [wechat-decrypt](https://github.com/ylytdeng/wechat-decrypt) 代替 vchat 内置解密 |
| 内存扫描找到 key 但 salt 不匹配 | vchat 内置扫描器只认 `WeChat.exe`，无法正确扫描 `Weixin.exe` 主进程（PID 内存最大的那个） | wechat-decrypt 的 `find_all_keys_windows.py` 能正确扫描 `Weixin.exe` 并匹配 salt |
| 微信数据目录不在默认位置 | 新版微信数据通常在 `D:\xwechat_files\<wxid>\db_storage`，而非 `Documents\WeChat Files` | wechat-decrypt 自动检测，也可手动配置 `config.json` |
| `vchat history` 报 `database disk image is malformed` | 解密过程中 FTS 表的自定义 tokenizer 无法恢复 | 重新解密该 db（`python decrypt_db.py`），或直接用 SQL 查询跳过 FTS |
| vchat 软链接报 `ModuleNotFoundError: No module named 'vchat_core'` | Windows 上 `ln -sf` 实际做复制，`realpath` 不指向源目录 | 用 wrapper 脚本设置 `VCHAT_HOME` 环境变量 |

### vchat wrapper 脚本（Windows）

```bash
#!/usr/bin/env bash
# ~/.local/bin/vchat
export VCHAT_HOME="/path/to/vantasma-toolkit/cli/vchat"
export PYTHONIOENCODING=utf-8
exec python3 "$VCHAT_HOME/vchat" "$@"
```

### 数据刷新（Windows）

Windows 上不需要 `sudo wxrefresh`。直接重新运行解密即可：

```bash
cd /path/to/wechat-decrypt
python find_all_keys_windows.py && python decrypt_db.py
```

建议在做日报前确保微信保持运行状态，重新解密以获取最新消息。

---

## 触发方式

在 Claude Code 中说以下任何一句：

- 「做群日报」「给 XX 群做日报」
- 「XX 群今天聊了什么做个日报」
- 「整理一下今天 XX 群的对话」
- 「XX 群昨天聊了啥，做个总结」

---

## 输出

- `~/Desktop/群日报_<群名>_<日期>.html` — 杂志风 HTML，浏览器打开
- `~/Desktop/群日报_<群名>_<日期>.png` — 900px 宽长图 PNG（需 Chrome）
- 归档 `~/Documents/GroupDaily/<日期>_<群名>.json`

---

## 设计理念

- **时间故事线是骨架**（不是话题分类）
- **杂志风去 AI 化**：衬线字体 + 米黄底 + 留白 + 大编号
- **故事化叙事**：写短篇报道，不写会议总结
- **节制原则**：宁可少不要多，6-8 个节点就够了
- **金句原汁原味**：不改造原话
- **可分享性**：发朋友圈不丢人

---

## 目录结构

```
wechat-daily-summary/
├── SKILL.md                 ← Claude Code 读的主入口
├── README.md                ← 人读的说明
├── install.sh               ← 一键装依赖
├── scripts/
│   ├── check_env.py         环境自检
│   ├── make_daily.py        主编排
│   ├── render_html.py       HTML 渲染
│   ├── html_to_png.py       Chrome headless 截图
│   ├── extract_avatars.py   头像导出
│   ├── lookup_members.py    群成员 wxid 查询
│   ├── context_helper.py    群风格指纹
│   └── transcribe_voices.py 语音转写
├── references/
│   ├── design-principles.md 设计硬约束
│   ├── writing-style.md     写作风格
│   ├── story-schema.md      story.json 字段定义
│   ├── data-sources.md      数据源说明
│   ├── vchat-cli.md         vchat CLI 速查
│   ├── group-style.md       群风格指纹
│   └── windows-setup.md     Windows 安装指南（新增）
├── assets/
│   └── template.html        HTML 模板
└── LICENSE
```

---

## 依赖

- Python 3.9+
- Pillow（HTML 渲染辅助）
- Chrome / Chromium（截图为 PNG）
- vchat CLI + 已解密的微信数据库
- 可选：openai-whisper + silk-python（语音转写）

---

## License

MIT
