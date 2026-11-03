# DeepSeek Harness 从零构建 · 使用说明

这个仓库记录一条**从空工程写出自己的 DeepSeek Harness** 的学习路线：70 节连续教程、一份累计练习工程、一个可以直接阅读的静态站点，以及对应的参考图与专题文档。

- 仓库：<https://github.com/dddddd889/deepseek-harness-demo>
- 在线阅读：[70 节教程阅读站](https://dddddd889.github.io/deepseek-harness-demo/sites/harness-course/dist/)
- 课程路线首页：[DeepSeek Harness 课程](https://dddddd889.github.io/deepseek-harness-demo/)
- 课程入口：[tutorial/linear/README.md](https://github.com/dddddd889/deepseek-harness-demo/blob/main/tutorial/linear/README.md)
- 练习工程：[harness-own/](https://github.com/dddddd889/deepseek-harness-demo/tree/main/harness-own)

> 这是个人学习仓库，不是 DeepSeek Harness 官方仓库。原版实现以 `deepseek-harness` 子模块固定的提交为准；“当前课次测试通过”不等于“原版全部功能已复刻”，完整缺口见 [COVERAGE.md](https://github.com/dddddd889/deepseek-harness-demo/blob/main/tutorial/linear/COVERAGE.md)。

## 选择你的入口

| 我想…… | 看这里 |
| --- | --- |
| 先读课程，不安装任何东西 | [在线阅读站](https://dddddd889.github.io/deepseek-harness-demo/sites/harness-course/dist/) |
| 在本机把练习工程跑起来 | [练习工程](练习工程) |
| 了解每个目录和文件的作用 | [仓库结构](仓库结构) |
| 按课次系统学习 | [课程阅读](课程阅读) |
| 准备环境、排查运行问题 | [快速开始](快速开始) · [常见问题](常见问题) |

## 三分钟跑起来

只需要 Git 和 Bun 1.3.14；只阅读课程时不需要本机环境。

```sh
git clone https://github.com/dddddd889/deepseek-harness-demo.git
cd deepseek-harness-demo
bun --version                 # 应输出 1.3.14
cd harness-own
bun install --frozen-lockfile --ignore-scripts
bun run start "你好"
```

完整的工具链检查、子模块初始化、阅读站构建与验证命令见[快速开始](快速开始)。

## 这个仓库里有什么

- **70 节主线教程**：`tutorial/linear/`，从 000 到 069 连续累计。每页包含场景、调用链、时序图、代码、运行命令、断点、验收与闭卷重做。
- **累计练习工程**：`harness-own/`，保留现有进度继续做，不按第 000 步覆盖。
- **静态阅读站**：`sites/harness-course/`，构建后发布到 GitHub Pages。
- **专题与历史资料**：`reference/`、`lessons/`、`assets/`、`harness-from-zero/`、`harness-lab/` 等，用于参考和对照。

各目录的职责与关系见[仓库结构](仓库结构)。

## 建议的学习方式

1. 先看[系统总览：领域、组件与课程拼图](https://github.com/dddddd889/deepseek-harness-demo/blob/main/tutorial/linear/ARCHITECTURE.md)，知道各组件在课程序列中的位置。
2. 从 [000](https://github.com/dddddd889/deepseek-harness-demo/blob/main/tutorial/linear/lessons/000.md) 开始，一次只读下一页。
3. 在自己的工程里写文件、跑命令、设断点；按每页的“运行命令与通过标准”验收。
4. 离开提示重做一次，把实际结果和卡点记到 `harness-own/LEARNING.md`。
5. 遇到与原版行为不一致时，先看该页末尾的“原版差距”，再看 [COVERAGE.md](https://github.com/dddddd889/deepseek-harness-demo/blob/main/tutorial/linear/COVERAGE.md)。

## 维护

- 课程页由 `tutorial/linear` 下的生成器构建，不要直接修改 `lessons/*.md`。
- 阅读站由 `sites/harness-course` 构建，`dist/` 是构建产物。
- 发布与重新生成的命令见[课程阅读](课程阅读)的“发布与维护”一节。

---

本 Wiki 是仓库的使用入口；具体技术细节以仓库内的 Markdown 和代码为准。
