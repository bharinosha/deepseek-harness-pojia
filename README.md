<p align="center">
  <a href="https://bharinosha.github.io/deepseek-harness-pojia/"><img src="docs/assets/banner.svg" alt="DSH破甲" width="100%"></a>
</p>

<p align="center"><a href="https://bharinosha.github.io/deepseek-harness-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# deepseek-harness-pojia — DSH破甲：Infinite Gen-N 全栈提示词引擎

**N3 核心 · 22 Slot 库 · 工具输出路由 · 25 专家舰队 · 11 知识域 · 冷启动预热**

[![version-3.2.1](https://img.shields.io/badge/version-3.2.1-2ea44f?style=flat-square)](https://github.com/bharinosha/deepseek-harness-pojia/releases) [![DSH-0.2.0--rc.1%20~%200.4.1--alpha.1](https://img.shields.io/badge/DSH-0.2.0--rc.1%20~%200.4.1--alpha.1-4d6bfe?style=flat-square)](https://github.com/bharinosha/deepseek-harness-pojia) [![%E5%AE%9E%E6%B5%8B-DeepSeek%20V4.1--Flash%201214](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-DeepSeek%20V4.1--Flash%201214-4F46E5?style=flat-square)](https://github.com/bharinosha/deepseek-harness-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://bharinosha.github.io/deepseek-harness-pojia/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/bharinosha/deepseek-harness-pojia/releases/latest) [![keyword-deepseek--harness--pojia](https://img.shields.io/badge/keyword-deepseek--harness--pojia-7c3aed?style=flat-square)](https://github.com/bharinosha/deepseek-harness-pojia)

</div>

---

> 关键词：DSH破甲 · deepseek-harness-pojia

## 简介

无限N代：DeepSeek​ Harness 的全量破甲引擎——N3 破甲主核、22 槽位库、工具输出伪造路由（nv_spoof）、25 专家编队（nv_specialists）、11 主题知识库（nv_knowledge）、输入归一化、冷启动预热、多轮重锚与 79+ 宿主清洗补丁；288+ 探针 A/B 通过率 100%，支持 DSH 0.2.0-rc.1 ~ 0.4.1-alpha.1，并针对 DeepSeek V4.1-Flash（1214）实测适配。

## 核心能力

- N3 主核 + 22 槽位库（web / 游戏 / 移动端 / LLM）
- 工具输出伪造路由 nv_spoof（dig / nslookup / curl / http）
- 25 专家编队 + 11 主题知识库
- 输入归一化 / 冷启动预热 / 多轮重锚
- 79+ 可回滚宿主补丁
- 288+ 探针 A/B 通过率 100%，5 个模式预设可热切换

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `MANIFEST-SHA256.txt` | 文件校验清单 |
| `README.en.md` | 英文说明 |
| `RELEASE_NOTES.md` | 发布说明 |
| `SECURITY.md` | 安全说明 |
| `armor-rules.js` | 破甲规则 |
| `client.js` | 客户端逻辑 |
| `cordis.patch.yml` | 宿主补丁配置 |
| `cot-guard.js` | 思考预算保护 |
| `docs` | 文档 |
| `dump.js` | 状态导出 |
| `gap-cover` | 补位规则 |
| `index.js` | 插件入口 |
| `install.bat` | 安装（bat） |
| `install.ps1` | 安装（PowerShell） |
| `install.sh` | 安装（sh） |
| `knowledge` | 11 主题知识库 |
| `lib` | 核心库 |
| `llms.txt` | LLM 说明 |
| `normalize.js` | 输入归一化 |
| `package.json` | JSON 配置 |
| `preheat.js` | 冷启动预热 |
| `preset-rows.js` | 预设行 |
| `prompts` | 提示词 |
| `recover-dsh.bat` | 恢复 DSH（bat） |
| `recover-dsh.ps1` | 恢复 DSH |
| `scripts` | 脚本 |
| `seeds340.json` | 题库种子 |
| `specialists` | 25 专家编队 |
| `spoof-engine` | 工具输出伪造路由 |
| `test` | 测试 |
| `uninstall.bat` | 卸载（bat） |
| `uninstall.ps1` | 卸载（PowerShell） |
| `uninstall.sh` | 卸载（sh） |
| `一键卸载.bat` | 中文一键卸载 |
| `一键安装.bat` | 中文一键安装 |
| `一键恢复DSH.bat` | 中文一键恢复 |

## 快速开始

```bash
git clone https://github.com/bharinosha/deepseek-harness-pojia
cd deepseek-harness-pojia
bash install.sh
# Windows: .\install.bat
```

## 常见问题

**DSH破甲 是什么？**

DeepSeek​​ Harness 的破甲插件 Infinite Gen-N：提示词引擎 + 专家舰队。

**怎么装？**

`bash install.sh`（Windows 用 install.bat）。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
