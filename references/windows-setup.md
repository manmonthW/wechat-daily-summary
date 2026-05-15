# Windows 安装指南（新版微信 4.x）

> 2026-05-14 实测通过。适用于 Windows 11 + 新版微信（Weixin.exe / WeChatAppEx.exe）。

## 背景

新版微信（2024年后重构版）在 Windows 上的变化：

- 主进程名从 `WeChat.exe` 改为 `Weixin.exe`
- 渲染进程用 `WeChatAppEx.exe`（类 Electron 架构）
- 数据目录从 `Documents\WeChat Files` 改为 `D:\xwechat_files`（或其他盘）
- 数据库仍是 SQLCipher v4 加密，但 key 存储位置变了

vchat 和 PyWxDump 等旧工具**无法识别新版微信进程**，需要用 [wechat-decrypt](https://github.com/ylytdeng/wechat-decrypt) 来完成密钥提取和解密。

## 一、安装 wechat-decrypt

```bash
git clone https://github.com/ylytdeng/wechat-decrypt.git
cd wechat-decrypt
pip3 install pycryptodome zstandard
```

配置 `config.json`（首次运行会自动检测，也可手动写）：

```json
{
    "db_dir": "D:\\xwechat_files\\<你的wxid>\\db_storage",
    "keys_file": "all_keys.json",
    "decrypted_dir": "C:\\Users\\<你的用户名>\\.vchat\\data\\decrypted",
    "wechat_process": "Weixin.exe"
}
```

关键点：
- `db_dir`：你的微信数据库目录。通常在 `D:\xwechat_files\<wxid_xxx>\db_storage`
- `decrypted_dir`：设为 `~/.vchat/data/decrypted` 这样 vchat 能直接读取

## 二、提取密钥 + 解密

**确保微信桌面版正在运行且已登录**，然后：

```bash
python find_all_keys_windows.py   # 扫描 Weixin.exe 内存提取 key
python decrypt_db.py              # 用 key 解密所有 db
```

典型输出：
```
找到 23 个数据库, 23 个不同的salt
[+] Weixin.exe PID=20688 (627MB)
扫描完成: 7.3s, 5 个进程, 174 hex模式
结果: 23/23 salts 找到密钥
解密数据量: 1.1GB
```

## 三、安装 vchat CLI

```bash
cd /path/to/vantasma-toolkit/cli/vchat
bash install.sh
pip3 install cryptography zstandard
```

Windows 上 `ln -sf` 实际做的是复制而非软链接，导致 vchat 找不到 `vchat_core` 模块。解决方案是用 wrapper 脚本：

创建 `~/.local/bin/vchat`：
```bash
#!/usr/bin/env bash
export VCHAT_HOME="/path/to/vantasma-toolkit/cli/vchat"
export PYTHONIOENCODING=utf-8
exec python3 "$VCHAT_HOME/vchat" "$@"
```

## 四、验证

```bash
vchat doctor       # 应该全绿
vchat ls 10        # 看最近 10 个会话
vchat history "某群" -n 100   # 拉消息
```

## 五、数据刷新

每次做日报前，建议重新解密以获取最新消息：

```bash
cd /path/to/wechat-decrypt
python find_all_keys_windows.py && python decrypt_db.py
```

或者写一个 `refresh.bat`：
```batch
@echo off
cd /d C:\path\to\wechat-decrypt
python find_all_keys_windows.py && python decrypt_db.py
echo Done!
pause
```

## 六、常见问题

### Q: `database disk image is malformed`

某些 db 的 FTS 表使用了微信自定义 tokenizer（`MMFtsTokenizer`），在标准 SQLite 里无法加载。这不影响主要消息查询，但可能导致 `vchat search --fast` 失败。

解决：重新运行 `python decrypt_db.py` 覆盖解密。如果仍然出错，说明是 FTS 表结构本身的问题，不影响 `vchat history` 等核心功能。

### Q: 找不到微信数据目录

检查路径：
1. `%APPDATA%\Tencent\xwechat\config\` 下的 ini 文件里有数据根目录
2. 常见位置：`D:\xwechat_files\`、`C:\Users\<user>\Documents\xwechat_files\`
3. 微信设置 → 文件管理 可以看到

### Q: key 提取失败 / 0 个匹配

确保：
1. 微信桌面版**正在运行且已登录**（不是手机微信）
2. 用管理员权限运行（部分情况需要）
3. 检查 `Weixin.exe` 进程是否存在：`tasklist | grep -i weixin`

### Q: GBK 编码错误

vchat 输出含 Unicode 字符，Windows 默认 GBK 编码会报错。解决：

```bash
export PYTHONIOENCODING=utf-8
# 或在 wrapper 脚本里加这行
```
