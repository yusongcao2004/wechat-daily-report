# WeChat Daily Report Checker

[English](README.md) · 简体中文 · [Deutsch](README.de.md)

一个 fail-closed（出错即停、默认不发送）的 Windows 桌面自动化工具，检查指定微信群里以图片形式提交的日报，找出未交或迟交的情况，并生成结构化汇总。它只使用已经登录的微信桌面窗口；不读取、也不解密微信数据库。

这是一个 Windows 微信群日报检查程序：每天读取指定群聊在设定时间段内的图片日报，统计已交、未交、迟交和重复提交，并生成中文汇总。

这是一个独立的非官方项目，与腾讯或微信没有关联。

## 安全和隐私默认设置

- 真正发送到群里的功能**默认关闭**。
- 发送需要同时打开三道闸：`send_report_to_group: true`、`runtime.dry_run: false`，以及明确的命令行参数 `--send`。
- 定时任务安装脚本默认只创建预览任务，除非传入 `-EnableSend`。
- 真实的员工配置、群名、截图、OCR 证据、报告和日志都不进 Git。
- 程序通过可见的 Windows 界面工作，不绕过登录、加密或访问控制。

## 能做什么

- 在已登录的 Windows 客户端中打开配置好的微信群
- 截取有限数量的可见消息页面
- 用本地 Tesseract OCR 提取时间戳、发送人和图片标记
- 匹配配置好的员工姓名和别名
- 标出未交、迟交和重复提交
- 根据配置的关键词提取有限长度的工作相关文字摘要
- 在本地写出原始观察记录、分析结果、证据和一份 Markdown 报告
- 明确开启后，可选择把最终报告粘贴回群里

## 环境要求

- Windows 10 或 11
- Python 3.11+
- 已登录的微信桌面版
- 带中文（`chi_sim`）和英文语言数据的 Tesseract OCR
- 采集运行期间保持一个未锁定的交互式桌面会话

## 安装

```powershell
git clone https://github.com/<your-account>/wechat-daily-report.git
cd wechat-daily-report
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
copy employees.example.yaml employees.yaml
copy settings.example.yaml settings.yaml
```

如果 Tesseract 不在 `PATH` 上，在 `settings.yaml` 里设置它的本地路径：

```yaml
runtime:
  tesseract_cmd: "C:\\Program Files\\Tesseract-OCR\\tesseract.exe"
```

## 配置

`employees.yaml` 包含真实姓名和别名，必须只留在本地：

```yaml
employees:
  - name: 张三
    aliases: ["张三", "Zhang San"]
    active: true
```

`settings.yaml` 定义群、采集时间段、输出路径和发送闸门。从提供的示例开始，它故意设为 dry-run。

## 预览运行

安全的预览模式不需要任何参数：

```powershell
python -m wechat_daily_report --settings settings.yaml --employees employees.yaml
```

报告会打印出来并保存在本地，但不会发到微信。也可以用 `--dry-run` 作为明确的覆盖选项。

## 开启群发送

先检查多次预览运行的结果。然后设置两道本地配置闸门：

```yaml
wechat:
  send_report_to_group: true

runtime:
  dry_run: false
```

真正发送仍然需要命令行这道闸：

```powershell
python -m wechat_daily_report --settings settings.yaml --employees employees.yaml --send
```

## Windows 定时任务

只预览的安装：

```powershell
.\install_windows_task.ps1 -ProjectDir (Get-Location).Path
```

只有在预览验证之后，才明确安装一个允许发送的任务：

```powershell
.\install_windows_task.ps1 -ProjectDir (Get-Location).Path -EnableSend
```

任务使用当前 Windows 用户，需要交互式桌面，并以最低权限运行。

## 本地输出

每次运行写入 `reports/YYYY-MM-DD/`：

- `messages.json`：OCR 得到的观察记录
- `analysis.json`：每位员工的提交状态
- `report.md`：渲染好的群报告
- `error.md`：采集无法完成时的失败报告

作为证据的截图写在 `evidence/` 下。这些目录可能包含个人数据，已被 Git 忽略。

## 测试

```powershell
python -m pytest -q
```

单元测试覆盖报告分析、渲染、安全的默认配置，以及多道闸门的发送判断。GitHub Actions 在 Windows 上用 Python 3.11 和 3.12 运行它们。

## 已知局限

- 微信界面改动可能破坏窗口查找或 OCR 对布局的假设。
- OCR 可能误读发送人姓名、时间戳或图片标记；推广阶段的报告需要人工复核。
- 电脑必须保持唤醒、未锁定，并登录微信。
- 第一个版本只检测图片提交；不判断图片质量，也不判断报告内容是否属实。
- 使用时需遵守所在组织的政策、知情同意要求、微信条款和适用的隐私法律。

## 许可

Copyright (c) 2026. All rights reserved. 源码公开仅供作品集审阅和个人参考；不授予任何复用许可。
