# local-latex-maker
生成pdf的Codex技能

## 用途

让 Codex 使用本机 LaTeX 工具生成可复现的 PDF。根据语言与现有工程选择 XeLaTeX、LuaLaTeX、pdfLaTeX 或经典 LaTeX，在结果目录保留 TeX、最终 PDF 和输入资料副本，把编译中间文件放入 `buffer/`。

## 安装

```bash
git clone https://github.com/ErenYeager-LJS/local-latex-maker.git
```

把仓库目录作为 `local-latex-maker` 文件夹安装到 Codex 的 skills 目录，通常是 `%USERPROFILE%\.codex\skills\`。已有同名 skill 时先保留原文件，再决定是否替换。

## 环境

- 安装本地 TeX 发行版，并让所需编译器能够在命令行中找到。中文文档优先使用 XeLaTeX。
- 验证输出使用 `pdfinfo`、`pdftotext`，版式检查还使用 `pdftoppm`。这些工具通常由 Poppler 提供。
- 此仓库不附带 TeX、Poppler、字体或论文资料，需要按实际任务准备。

## 使用

在 Codex 中选择 `$local-latex-maker`，例如输入以下请求。

> 使用 $local-latex-maker，把我的内容生成中文 PDF，保留 TeX 源码，所有编译中间文件放入结果文件夹的 buffer 中。

默认产物结构如下。

```text
<topic>_pdf/
  <topic>.tex
  <topic>.pdf
  buffer/
  <copied_input_files>
```

具体规则见 [SKILL.md](SKILL.md)，界面配置在 [agents/openai.yaml](agents/openai.yaml)。此 skill 引导 Codex 执行工作，不是单独运行的 PDF 转换软件。

## 来源

由 [ErenYeager-LJS](https://github.com/ErenYeager-LJS) 整理发布。此版本从本机已安装的同名 skill 原样同步，安装说明另行补充。
