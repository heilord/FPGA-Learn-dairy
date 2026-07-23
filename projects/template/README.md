# 项目模板

## 目录结构

```
项目名/
├── rtl/       # Verilog 源文件
├── sim/       # 仿真 testbench
├── par/       # Quartus 项目文件（.qpf、.qsf）
└── README.md  # 项目说明
```

## 使用方式

复制这个模板作为新项目的起点：

```
xcopy projects\template projects\新项目名 /E /I
```

然后：
1. 在 `rtl/` 中写代码
2. 在 `sim/` 中写 testbench
3. 在 `par/` 中创建 Quartus 项目
4. 写好 `README.md` 说明
