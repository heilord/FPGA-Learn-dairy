# FPGA 学习笔记 — 设计方案

> **定位调整**：从"通用教科书" → **"个人学习笔记 + 心得体会"**  
> 基于 正点原子（开拓者 · EP4CE10）视频课程，记录自己的学习历程

---

## 1. 仓库命名建议

| 名称 | 说明 | 推荐 |
|------|------|------|
| **`fpga-learning-notes`** | "FPGA 学习笔记"——个人知识库风格，适合长期维护 | ⭐ 首选 |
| `my-fpga-journey` | "我的 FPGA 之旅"，带叙事感 | 备选 |
| `fpga-notes-ep4ce10` | 包含具体芯片型号，精准定位 | 备选 |

**推荐理由**：[`fpga-learning-notes`] 简洁明了，体现"个人笔记"的定位，比 handbook 更适合记录学习心得。未来如果想公开分享，也不显得过于正式。

### 仓库描述

> 🚀 我的 FPGA 学习笔记 — 基于正点原子开拓者 EP4CE10，跟着视频一步步学习 Verilog 的记录与心得。包含课程笔记、实验代码、踩坑记录和项目实践。

### 主题标签

`fpga` `verilog` `ep4ce10` `cyclone-iv` `正点原子` `learning-notes` `beginner`

---

## 2. 整体目录结构

```
fpga-learning-notes/
│
├── README.md                        # 首页——仓库介绍+学习进度
├── LICENSE                          # 开源许可证
│
├── docs/                            # 核心文档目录
│   ├── preface.md                   # 前言：为什么学 FPGA、学习计划
│   │
│   ├── 01-fpga-basics/              # 第一部分：FPGA 认知入门
│   │   ├── README.md                # 本节学习概览
│   │   ├── 01-what-is-fpga.md       # 什么是 FPGA【我的理解】
│   │   ├── 02-fpga-architecture.md  # FPGA 内部长什么样
│   │   ├── 03-fpga-dev-flow.md      # 开发一套流程是怎样的
│   │   └── 04-board-intro.md        # 我的开发板：开拓者 EP4CE10 介绍
│   │
│   ├── 02-verilog-basics/           # 第二部分：Verilog 语法基础
│   │   ├── README.md                # 本节学习概览
│   │   ├── 01-first-module.md       # 第一个模块——module 长什么样
│   │   ├── 02-data-types.md         # 数据类型与数值表示
│   │   ├── 03-operators.md          # 运算符
│   │   ├── 04-combinational-logic.md# 组合逻辑（assign + always @(*)）
│   │   ├── 05-sequential-logic.md   # 时序逻辑（always @(posedge clk)）
│   │   ├── 06-state-machine.md      # 状态机入门
│   │   └── 07-testbench.md          # 写 Testbench 做仿真
│   │
│   ├── 03-tools/                    # 第三部分：开发工具
│   │   ├── README.md                # 本节学习概览
│   │   ├── 01-quartus-install.md    # Quartus II 安装与配置
│   │   ├── 02-create-project.md     # 新建项目
│   │   ├── 03-compile-download.md   # 编译与下载
│   │   ├── 04-modelsim.md           # ModelSim 仿真
│   │   ├── 05-signaltap.md          # Signal Tap 逻辑分析仪
│   │   └── 06-git-for-fpga.md       # FPGA 项目怎么用 Git
│   │
│   ├── 04-basic-experiments/        # 第四部分：基础实验（正点原子课程主线）
│   │   ├── README.md                # 本节学习概览
│   │   ├── 01-led-flowing.md        # 实验1：LED 流水灯
│   │   ├── 02-key-debounce.md       # 实验2：按键消抖
│   │   ├── 03-digital-tube.md       # 实验3：数码管静态显示
│   │   ├── 04-digital-tube-dynamic.md# 实验4：数码管动态扫描
│   │   ├── 05-buzzer.md             # 实验5：蜂鸣器
│   │   ├── 06-key-control-led.md    # 实验6：按键控制 LED
│   │   ├── 07-interrupt.md          # 实验7：中断式按键
│   │   ├── 08-frequency-divider.md  # 实验8：分频器设计
│   │   └── 09-comprehensive.md      # 实验9：综合小实验
│   │
│   ├── 05-communication/            # 第五部分：通信接口
│   │   ├── README.md                # 本节学习概览
│   │   ├── 01-uart-tx.md            # UART 发送模块
│   │   ├── 02-uart-rx.md            # UART 接收模块
│   │   ├── 03-uart-loopback.md      # UART 回环测试
│   │   ├── 04-spi-master.md         # SPI 主机
│   │   ├── 05-spi-flash.md          # SPI Flash 读写
│   │   ├── 06-i2c-eeprom.md         # I2C EEPROM 读写
│   │   └── 07-rs232.md              # RS232 串口通信
│   │
│   ├── 06-advanced-peripherals/     # 第六部分：高级外设驱动
│   │   ├── README.md                # 本节学习概览
│   │   ├── 01-vga-colorbar.md       # VGA 彩条显示
│   │   ├── 02-vga-picture.md        # VGA 图片显示
│   │   ├── 03-ps2-keyboard.md       # PS2 键盘驱动
│   │   ├── 04-sd-card.md            # SD 卡读写
│   │   ├── 05-adc-driver.md         # ADC 驱动
│   │   └── 06-dac-driver.md         # DAC 驱动
│   │
│   ├── 07-projects/                 # 第七部分：综合项目
│   │   ├── README.md                # 本节学习概览
│   │   ├── 01-digital-clock.md      # 项目1：数字时钟
│   │   ├── 02-frequency-meter.md    # 项目2：频率计
│   │   ├── 03-snake-game.md         # 项目3：贪吃蛇游戏
│   │   ├── 04-simple-calculator.md  # 项目4：简易计算器
│   │   └── 05-my-own-project.md     # 项目5：自己的项目（预留）
│   │
│   ├── 08-advanced-topics/          # 第八部分：进阶提高
│   │   ├── README.md                # 本节学习概览
│   │   ├── 01-timing-analysis.md    # 时序分析入门
│   │   ├── 02-design-optimization.md# 设计优化技巧
│   │   ├── 03-pipeline-design.md    # 流水线设计思想
│   │   ├── 04-clock-domain.md       # 跨时钟域处理
│   │   ├── 05-fifo-design.md        # FIFO 设计与实现
│   │   └── 06-common-errors.md      # 常见错误与排查
│   │
│   └── appendix/                    # 附录
│       ├── verilog-cheatsheet.md    # Verilog 速查表
│       ├── glossary.md              # 术语表
│       ├── resources.md             # 学习资源推荐
│       └── faq.md                   # 常见问题
│
├── projects/                        # 配套项目代码（实际工程文件）
│   ├── template/                    # 项目模板
│   │   ├── rtl/                     # 源码目录
│   │   ├── sim/                     # 仿真目录
│   │   ├── par/                     # Quartus 项目目录
│   │   └── README.md                # 项目说明
│   ├── 01-led-flowing/             # LED 流水灯工程
│   ├── 02-key-debounce/            # 按键消抖工程
│   ├── 03-uart-loopback/           # UART 工程
│   └── ...                          # 后续逐步增加
│
└── images/                          # 图片资源
    ├── board-photo.jpg              # 开发板照片
    ├── flow-charts/                 # 流程图
    └── screenshots/                 # 仿真波形截图
```

---

## 3. 内容风格说明

### 每篇文章的标准结构（个人笔记风格）

```
# 实验/主题名称

## 📌 今天学了什么
（用自己话概括这节课的核心内容）

## 🧠 我的理解
（用自己的语言重新解释概念，而不是照抄视频）
> 例：一开始我以为 LUT 是什么黑科技，后来发现其实就是查表...

## 📝 笔记要点
- 要点 1
- 要点 2
- ...

## 🔧 代码实现
（放自己写的代码，加上注释说明为什么这么写）

## ⚠️ 踩坑记录
（遇到什么问题，怎么解决的）
> 例：编译报错 Error (10170)... 原因是 module 端口声明写错了

## 💡 心得体会
（对这节课的感悟、与其他知识的联系、自己的思考）

## 📎 参考资料
- 正点原子视频第 X 讲
- 官方文档链接
```

### 语气风格

- **第一人称**："我学到了...", "我的理解是...", "这里我踩了个坑..."
- **口语化但清晰**：像在跟朋友讲你学到了什么
- **诚实记录困惑**：不懂就是不懂，记录下当时的疑问和解决过程
- **渐进式**：随着学习深入，可以回头补充或修正之前的理解

---

## 4. 各章节内容大纲（个人笔记版）

### 前言 `docs/preface.md`

| 段落 | 内容 |
|------|------|
| 为什么要学 FPGA | 个人动机——为什么想做硬件 |
| 我的背景 | 之前有什么基础（数字电路？C 语言？） |
| 学习路线 | 准备怎么学、跟谁的视频、用的什么板子 |
| 开发板信息 | 正点原子开拓者 EP4CE10，Quartus II |
| 这个笔记怎么用 | 记录学习历程，方便复习，也希望能帮到其他人 |
| 更新计划 | 按视频顺序更新，随学随记 |

---

### 第一部分：FPGA 认知入门（docs/01-fpga-basics/）

| 文章 | 内容方向 |
|------|---------|
| `01-what-is-fpga.md` | 用自己的话解释 FPGA——可编程硬件、LUT 查表原理、与单片机的区别【我的理解】 |
| `02-fpga-architecture.md` | EP4CE10 的内部结构：LE、M9K、PLL，对照正点原子板子的芯片手册看 |
| `03-fpga-dev-flow.md` | 从代码到下载的完整流程，配合 Quartus 界面截图记录每一步 |
| `04-board-intro.md` | 我的开发板——开拓者 EP4CE10 板载资源一览（LED、按键、数码管、VGA 口等） |

---

### 第二部分：Verilog 语法基础（docs/02-verilog-basics/）

| 文章 | 内容方向 |
|------|---------|
| `01-first-module.md` | 第一个 module——端口声明、wire/reg 区别【我的理解】 |
| `02-data-types.md` | reg vs wire、parameter、localparam，数值表示 |
| `03-operators.md` | 算术/逻辑/位运算/拼接，注意事项 |
| `04-combinational-logic.md` | assign、always @(*)、case、if-else【踩坑：组合逻辑的 Latch】 |
| `05-sequential-logic.md` | always @(posedge clk)、同步/异步复位、阻塞与非阻塞赋值【核心理解】 |
| `06-state-machine.md` | 三段式状态机写法，结合实例理解 Moore 和 Mealy |
| `07-testbench.md` | 写 Testbench 的方法，$display、$monitor、波形查看 |

---

### 第三部分：开发工具（docs/03-tools/）

| 文章 | 内容方向 |
|------|---------|
| `01-quartus-install.md` | Quartus II 安装过程、设备库选择、License 配置（附截图） |
| `02-create-project.md` | 新建项目步骤、器件选择 EP4CE10F17C8、添加文件 |
| `03-compile-download.md` | 编译流程、Pin Planner 分配引脚、Programmer 下载 SOF 文件 |
| `04-modelsim.md` | ModelSim 联合仿真、波形查看、常见仿真问题 |
| `05-signaltap.md` | Signal Tap 逻辑分析仪——在线抓波形调试 |
| `06-git-for-fpga.md` | FPGA 项目怎么用 Git、.gitignore 怎么写、哪些文件要提交 |

---

### 第四部分：基础实验（docs/04-basic-experiments/）

每个实验对应正点原子视频的一讲，记录自己的实现过程。

| 实验 | 核心知识点 | 个人笔记重点 |
|------|-----------|-------------|
| `01-led-flowing.md` | 分频、移位寄存器 | 第一个跑通的实验！记录激动的心情和踩的坑 |
| `02-key-debounce.md` | 按键抖动、消抖原理、计数器 | 为什么需要消抖？20ms 怎么来的？ |
| `03-digital-tube.md` | 七段码、译码器 | 段选、位选、共阳极/共阴极区别 |
| `04-digital-tube-dynamic.md` | 动态扫描、刷新频率 | 人眼视觉暂留、扫描频率计算 |
| `05-buzzer.md` | 分频控制频率 | 有源无源区别、PWM 驱动 |
| `06-key-control-led.md` | 边沿检测、状态锁存 | 按键按下/释放的判断逻辑 |
| `07-interrupt.md` | 中断思想、优先级 | 硬件中断 vs 软件中断思维差异 |
| `08-frequency-divider.md` | 奇偶分频、占空比 | 偶数分频简单、奇数分频怎么做？ |
| `09-comprehensive.md` | 综合运用 | 把前面实验组合起来做一个小系统 |

---

### 第五部分：通信接口（docs/05-communication/）

| 实验 | 核心知识点 | 个人笔记重点 |
|------|-----------|-------------|
| `01-uart-tx.md` | 波特率、数据帧、移位发送 | 时序图理解——UART 空闲时拉高 |
| `02-uart-rx.md` | 起始位检测、采样、接收状态机 | 中间采样 vs 边缘采样 |
| `03-uart-loopback.md` | 收发联调 | 串口助手验证——看到回显的成就感 |
| `04-spi-master.md` | SPI 模式、CPOL/CPHA | 4 种模式的区别，时序图对照 |
| `05-spi-flash.md` | SPI Flash 指令、状态机 | 正点原子板载 Flash 读写实验 |
| `06-i2c-eeprom.md` | I2C 时序、起始/停止/应答 | I2C 比 SPI 复杂在哪 |
| `07-rs232.md` | RS232 电平、DB9 接口 | 为什么 UART 不等于 RS232 |

---

### 第六部分：高级外设驱动（docs/06-advanced-peripherals/）

| 实验 | 核心知识点 |
|------|-----------|
| `01-vga-colorbar.md` | VGA 时序、行场同步、像素时钟 |
| `02-vga-picture.md` | MIF/HEX 文件、ROM 存储图片 |
| `03-ps2-keyboard.md` | PS2 协议、扫描码 |
| `04-sd-card.md` | SD 卡协议、SPI 模式读写 |
| `05-adc-driver.md` | ADC 控制时序、数据读取 |
| `06-dac-driver.md` | DAC 控制、波形生成 |

---

### 第七部分：综合项目（docs/07-projects/）

| 项目 | 涉及知识 | 说明 |
|------|---------|------|
| `01-digital-clock.md` | 分频+计时+数码管+按键 | 综合前面多个模块 |
| `02-frequency-meter.md` | 等精度测量+UART+数码管 | 频率测量原理在 FPGA 的实现 |
| `03-snake-game.md` | VGA+状态机+按键 | 第一个游戏项目 |
| `04-simple-calculator.md` | 矩阵键盘+运算器+数码管 | 四则运算实现 |
| `05-my-own-project.md` | 自由发挥 | 预留页面，记录自己独立完成的项目 |

---

### 第八部分：进阶提高（docs/08-advanced-topics/）

| 文章 | 内容 |
|------|------|
| `01-timing-analysis.md` | 建立/保持时间、Slack、最大频率——用正点原子的例子理解 |
| `02-design-optimization.md` | 面积换速度、流水线、资源共享 |
| `03-pipeline-design.md` | 流水线思想，用计算器例子说明 |
| `04-clock-domain.md` | 跨时钟域同步、亚稳态、双级触发器 |
| `05-fifo-design.md` | 同步/异步 FIFO、空满判断 |
| `06-common-errors.md` | 收集自己遇到的所有编译/仿真/下载错误及解决方法 |

---

### 附录

| 文件 | 内容 |
|------|------|
| `verilog-cheatsheet.md` | 自己整理的常用语法模板 |
| `glossary.md` | 学习中遇到的术语，用自己的话解释 |
| `resources.md` | 正点原子视频链接、官方文档、推荐书籍 |
| `faq.md` | 自己遇到的问题和解答 |

---

## 5. 建议的学习路径（按视频顺序）

```mermaid
flowchart LR
    A[认知入门] --> B[Verilog 基础]
    B --> C[工具上手]
    C --> D[基础实验<br>LED/按键/数码管/蜂鸣器]
    D --> E[通信接口<br>UART/SPI/I2C]
    E --> F[高级外设<br>VGA/PS2/SD卡]
    F --> G[综合项目]
    G --> H[进阶提高]
    
    D -.-> I[踩坑最多的阶段<br>多记录!]
    E -.-> J[时序图是关键<br>看懂再写代码]
```

### 各阶段说明

| 阶段 | 涵盖章节 | 学习方式 |
|------|---------|---------|
| **1️⃣ 认知入门** | 第一部分 | 看视频理解概念，不做实验，做好笔记 |
| **2️⃣ 语法基础** | 第二部分 | 边看视频边敲代码，每个语法点写个小样例仿真验证 |
| **3️⃣ 工具熟练** | 第三部分 | 跟着视频一步步操作，截图记录关键步骤 |
| **4️⃣ 基础实验** | 第四部分 | **重点阶段**——每个实验先看视频理解，自己写代码，编译下载验证 |
| **5️⃣ 通信接口** | 第五部分 | 时序图分析是关键，用 ModelSim 仿真验证时序再下载 |
| **6️⃣ 高级外设** | 第六部分 | 更复杂的时序控制，可以尝试自己先写再对照视频 |
| **7️⃣ 综合项目** | 第七部分 | 尝试不看视频独立完成，实在卡住了再看 |
| **8️⃣ 进阶提高** | 第八部分 | 按需学习，遇到问题回过头来查 |

### 学习习惯建议

1. **先看视频快进** → 整体了解这节课在讲什么
2. **自己写代码** → 不要复制粘贴，亲手敲一遍
3. **写笔记** → 用自己的话总结，顺手记录踩坑
4. **仿真验证** → 先仿真再下载，省时间
5. **遇到问题先自己排查** → 实在不行再看视频答案
6. **实验成功后在笔记里更新心得**

---

## 6. README.md 设计方案

### 定位：个人学习仓库首页

```
# FPGA 学习笔记 🚀

> 从零开始学 FPGA —— 正点原子开拓者 EP4CE10 学习记录

[![GitHub license](https://img.shields.io/github/license/xxx/fpga-learning-notes)](...)
[![Progress](https://img.shields.io/badge/progress-15%25-blue)](...)

---

## 📖 关于这个仓库

这是我的 FPGA 学习笔记仓库，记录我从零开始学习 FPGA 的完整历程。

### 我的装备
- **开发板**：正点原子 开拓者（EP4CE10F17C8）
- **软件**：Quartus II + ModelSim
- **语言**：Verilog
- **课程**：正点原子 FPGA 视频教程

---

## 📚 学习目录

### 🔰 入门篇
| 章节 | 状态 | 链接 |
|------|------|------|
| 第一部分：FPGA 认知入门 | ✅ 已完成 | [进入](docs/01-fpga-basics/) |
| 第二部分：Verilog 语法基础 | 🔄 学习中 | [进入](docs/02-verilog-basics/) |
| 第三部分：开发工具 | ⏳ 待开始 | [进入](docs/03-tools/) |

### 🧪 实验篇
| 章节 | 状态 | 链接 |
|------|------|------|
| 第四部分：基础实验 | ⏳ 待开始 | [进入](docs/04-basic-experiments/) |
| 第五部分：通信接口 | ⏳ 待开始 | [进入](docs/05-communication/) |
| 第六部分：高级外设驱动 | ⏳ 待开始 | [进入](docs/06-advanced-peripherals/) |

### 🏗️ 项目篇
| 章节 | 状态 | 链接 |
|------|------|------|
| 第七部分：综合项目 | ⏳ 待开始 | [进入](docs/07-projects/) |
| 第八部分：进阶提高 | ⏳ 待开始 | [进入](docs/08-advanced-topics/) |

---

## 🎯 学习进度

```
□□□□□□□□□□ 0%  —— 刚开始
█████░░░░░░░ 15% —— 进行中
```

### 已学内容
- [x] FPGA 是什么、内部架构
- [x] 开发流程、Quartus 安装
- [x] LED 流水灯实验

### 正在学
- [ ] Verilog 时序逻辑
- [ ] 按键消抖实验

### 计划学
- [ ] UART 串口通信
- [ ] VGA 显示控制

---

## 📝 最新笔记

> **[LED 流水灯——第一个 FPGA 程序](docs/04-basic-experiments/01-led-flowing.md)**
> 
> 终于跑通了第一个实验！本来以为很复杂，结果代码没多少行...
> 踩坑记录：管脚分配时把 LED 的 pin 搞反了，折腾了半个小时才发现...

---

## ⚠️ 我的踩坑合集

这里记录我遇到的各种问题和解决方法，方便自己和遇到同样问题的人。

| # | 问题 | 解决方法 |
|---|------|---------|
| 1 | Assignment output 没有声明为 reg | 在 always 块中赋值的变量必须是 reg 类型 |
| 2 | 编译提示无约束文件 | 需要创建 .sdc 时序约束文件 |
| 3 | ... | ... |

（详见 [常见错误与排查](docs/08-advanced-topics/06-common-errors.md)）

---

## 🤝 有用的话

如果你也在学 FPGA，希望这份笔记能对你有些帮助。  
如有错误欢迎指出，一起进步！

---

## 📄 许可证

[MIT License](LICENSE)
```

### README 设计要点

1. **学习进度条** —— 直观展示当前学习阶段，有成就感
2. **状态标签** —— 每章标注 ✅已完成 / 🔄学习中 / ⏳待开始
3. **最新笔记** —— 最近更新的内容置顶，激励自己持续更新
4. **踩坑合集** —— 快速入口，方便自己回顾也帮助他人
5. **个人风格** —— 语气平实，像在跟人聊天分享

---

## 7. 与正点原子视频的对应关系（建议）

| 视频章节 | 对应笔记章节 | 备注 |
|---------|-------------|------|
| 视频1-5：FPGA 概述 | 第一部分 01-04 | 概念为主 |
| 视频6-10：Verilog 基础 | 第二部分 01-04 | 语法基础 |
| 视频11-15：组合/时序 | 第二部分 04-05 | 重点理解阻塞赋值 |
| 视频16-20：状态机/仿真 | 第二部分 06-07 | 三段式写法 |
| 视频21-25：LED/按键 | 第四部分 01-06 | 开始动手！ |
| 视频26-30：数码管/蜂鸣器 | 第四部分 03-09 | 复杂逻辑 |
| 视频31-35：UART | 第五部分 01-03 | 第一个通信协议 |
| 视频36-40：SPI/I2C | 第五部分 04-06 | 时序理解 |
| 视频41-45：VGA | 第六部分 01-02 | 显示控制 |
| 视频46-50：综合项目 | 第七部分 | 融会贯通 |

---

## 8. 建议的实施顺序

| 步骤 | 内容 | 说明 |
|------|------|------|
| 1 | 创建 README.md + 目录结构 | 一次性把框架搭建好 |
| 2 | 学第一部分时写对应笔记 | 同步更新，学多少写多少 |
| 3 | 学第二部分时写对应笔记 | 每个语法点写小例子验证 |
| 4 | 学第三部分时截图+笔记 | 工具操作类，截图很有用 |
| 5 | **第四部分开始**：每做完一个实验，立刻写笔记 | 趁热打铁，记录踩坑 |
| 6 | 每完成一章更新 README 进度 | 保持首页进度可视化 |
| 7 | 积累一定内容后创建附录 | FAQ、速查表等持续更新 |

### 核心原则

> **不要一次性把所有文档写完！**
> 笔记的价值在于"当时当下"的记录。每学完一节课/做完一个实验，立刻打开对应文件写笔记。这个仓库会随着你的学习进度一起成长。

---

> **本方案文档版本**：v2.0（个人笔记版）  
> **更新日期**：2026-07-23  
> **目标读者**：自己（顺便帮到其他人）
