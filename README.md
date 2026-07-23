# FPGA 学习笔记 🚀

> 从零开始学 FPGA —— 正点原子开拓者 EP4CE10 学习记录

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 📖 关于

这是我的 FPGA 学习笔记仓库。跟着 **正点原子（开拓者 EP4CE10）** 的视频教程，从零开始学习 Verilog 和 FPGA 开发。

这里记录的是我自己的 **学习过程、代码实现、踩坑记录和心得体会**。

### 我的装备

| 项目 | 内容 |
|------|------|
| 🛠 开发板 | 正点原子 开拓者（EP4CE10F17C8） |
| 💻 软件 | Quartus II + ModelSim |
| 📝 语言 | Verilog |
| 📺 课程 | 正点原子 FPGA 视频教程 |

---

## 📚 学习目录

### 🔰 入门篇

| 章节 | 状态 | 说明 |
|------|------|------|
| [01. FPGA 认知入门](docs/01-fpga-basics/) | ⏳ 待开始 | 什么是 FPGA、内部架构、开发流程 |
| [02. Verilog 语法基础](docs/02-verilog-basics/) | ⏳ 待开始 | module、组合逻辑、时序逻辑、状态机 |
| [03. 开发工具](docs/03-tools/) | ⏳ 待开始 | Quartus 安装、编译下载、ModelSim 仿真 |

### 🧪 实验篇

| 章节 | 状态 | 说明 |
|------|------|------|
| [04. 基础实验](docs/04-basic-experiments/) | ⏳ 待开始 | LED 流水灯、按键消抖、数码管、蜂鸣器 |
| [05. 通信接口](docs/05-communication/) | ⏳ 待开始 | UART、SPI、I2C |
| [06. 高级外设](docs/06-advanced-peripherals/) | ⏳ 待开始 | VGA、PS2、SD 卡 |

### 🏗️ 项目篇

| 章节 | 状态 | 说明 |
|------|------|------|
| [07. 综合项目](docs/07-projects/) | ⏳ 待开始 | 数字时钟、频率计、游戏等 |
| [08. 进阶提高](docs/08-advanced-topics/) | ⏳ 待开始 | 时序分析、优化、调试技巧 |

### 📎 附录

| 文档 | 说明 |
|------|------|
| [Verilog 速查表](docs/appendix/verilog-cheatsheet.md) | 常用语法快速参考 |
| [术语表](docs/appendix/glossary.md) | FPGA 常用术语 |
| [学习资源](docs/appendix/resources.md) | 推荐资料链接 |
| [常见问题](docs/appendix/faq.md) | 自己遇到的问题汇总 |

---

## 🎯 学习进度

```
□□□□□□□□□□  0% —— 刚开始
```

### 已完成
- （暂无，开始学吧！）

### 正在学
- （等待你的第一次提交）

### 计划学
- LED 流水灯（第一个实验！）

---

## 📂 项目代码

所有实验和项目的完整工程文件在 [`projects/`](projects/) 目录下：

| 项目 | 说明 | 状态 |
|------|------|------|
| [01-led-flowing](projects/01-led-flowing/) | LED 流水灯工程 | 📦 已创建 |

每个项目包含：
- `rtl/` — Verilog 源文件
- `sim/` — 仿真文件
- `par/` — Quartus 项目文件
- `doc/` — 项目说明（你来写）

---

## 📝 笔记模板

每篇文章建议按以下格式写：

```markdown
# 标题

## 📌 今天学了什么
（用自己的话概括）

## 🧠 我的理解
（用自己语言解释概念）

## 📝 笔记要点
- ...

## 🔧 代码实现
（贴代码 + 注释）

## ⚠️ 踩坑记录
（遇到的问题和解决方法）

## 💡 心得体会
（感悟和思考）
```

---

## 🚀 Git 工作流（如何上传）

### 第一次上传到 GitHub

```bash
# 1. 在 GitHub 上新建一个仓库（不要勾选 README/LICENSE）
#    仓库名建议：fpga-learning-notes

# 2. 在本地初始化并推送
git init
git add .
git commit -m "🎉 初始化：搭建 FPGA 学习笔记骨架"
git branch -M main
git remote add origin https://github.com/你的用户名/fpga-learning-notes.git
git push -u origin main
```

### 每次学完新内容后提交

```bash
# 1. 查看改了什么
git status

# 2. 添加修改
git add .

# 3. 提交（写清楚这次学了什么）
git commit -m "📝 完成 LED 流水灯实验：记录代码实现和踩坑过程"

# 4. 推送到 GitHub
git push
```

### 提交信息规范（参考）

| 前缀 | 用途 | 示例 |
|------|------|------|
| `📝 笔记` | 新增或修改学习笔记 | `📝 笔记：FPGA 架构笔记完成` |
| `✨ 实验` | 完成一个实验 | `✨ 实验：LED 流水灯跑通` |
| `🐛 修复` | 修正错误 | `🐛 修复：UART 波特率计算错误` |
| `📦 项目` | 新建或更新工程 | `📦 项目：添加按键消抖工程` |
| `🔧 配置` | 修改项目配置 | `🔧 配置：更新 .gitignore` |
| `🎉 初始化` | 仓库初始化 | `🎉 初始化：搭建学习笔记框架` |

---

## 🤝 对你有帮助？

如果你也在学 FPGA，希望这份笔记能对你有些参考价值。  
如有错误欢迎指正！😊

---

## 📄 许可证

[MIT License](LICENSE)
