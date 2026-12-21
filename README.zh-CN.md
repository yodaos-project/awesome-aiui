<h1 align="center">Awesome AIUI</h1>

<p align="center">
  <img src="./logo.png" alt="Awesome AIUI logo" width="400" />
</p>

<p align="center">
  <a href="./README.md">English</a> | <a href="./README.zh-CN.md">简体中文</a>
</p>

精选 Rokid AIUI 官方与社区资源，涵盖开发工具、示例代码和开源应用。

## 目录

- [入门指南与源码](#入门指南与源码)
- [开发与调试工具](#开发与调试工具)
- [智能体技能](#智能体技能)
- [图形与渲染库](#图形与渲染库)
- [示例与实验](#示例与实验)
- [开源应用与智能体](#开源应用与智能体)
  - [编程智能体管理](#编程智能体管理)
  - [个人助手与实用工具](#个人助手与实用工具)
  - [运动与户外](#运动与户外)
  - [学习与游戏](#学习与游戏)
- [实践文章](#实践文章)
- [贡献](#贡献)

## 入门指南与源码

- [快速开始](https://open.rokid.com/aiui/guide/quickstart/quickstart?lang=zh-CN) - AIUI 官方入门指南
- [文档](https://open.rokid.com/aiui?lang=zh-CN) - AIUI 官方技术文档
- [AIUI Studio](https://aiui.rokid.com/) - AIUI 官方开发平台
- [设计规范](https://custom.rokid.com/prod/rokid_web/57e35cd3ae294d16b1b8fc8dcbb1b7c7/pc/cn/5a71b66dbc1e4689886c7aa437299f2b.html) - 面向 Rokid Glasses 的体验设计建议与规范
- [乐奇学院课程](https://t.rokid.com/n2w8u2o) - AIUI 课程与学习资料
- [GitHub](https://github.com/yodaos-project/AIUI) - AIUI 开源主仓库
- [Gitee](https://gitee.com/yodaos-project/AIUI) - AIUI 国内镜像仓库

## 开发与调试工具

- [aix](https://github.com/yodaos-project/aix) - AIUI 开发命令行工具
- [AIUI MCPKit](https://github.com/yodaos-project/aiui-mcpkit) - 使用 JavaScript 和 AIUI 构建交互式 MCP Apps，打包 AIUI 页面、Ink WebAssembly 渲染器和 MCP 服务器
- [DeepSeek Harness Rokid AIUI Toolkit](https://github.com/twinkle10010/dsh-rokid-aiui) - 将 Rokid AIUI 开发功能集成到 DeepSeek Harness 中
- [InkLab](https://github.com/1977744311/inklab) - AIUI 本地调试与测试工作台，支持热重载、多引擎版本并排对比、能力模拟和自动化截图回归测试 [@1977744311](https://github.com/1977744311)
- [Rokid AIUI Log Tool](https://github.com/MersiSun/rokid_aiui_logtool) - 面向 Rokid Glasses AIUI 智能体的日志工具

## 智能体技能

- [aiui-dev](https://github.com/yodaos-project/AIUI/tree/main/skills/aiui-dev) - AIUI 主仓库中的开发技能定义
- [Rokid AIUI Agent Skill](https://github.com/BreezeLife/rokid-aiui-agent-skill) - 用于生成、验证、预览和打包 AIUI 项目的社区技能，附 Focus Timer 示例 [@BreezeLife](https://github.com/BreezeLife)
- [AIUI 沉浸式 3DoF](https://github.com/EazyLee30/aiui-immersive-3dof) - 用于在 Rokid AIUI 上构建空间锚定场景的开发技能，提供支持头部追踪、镜腿手势和中日韩像素文字的项目模板 [@EazyLee30](https://github.com/EazyLee30)
- [Rokid EverMind Skills](https://github.com/EasonZhu1997/Rokid-EverMind-Skills) - 提供 JavaScript SDK，让 AIUI 应用接入 EverOS 长期记忆。另含为 Rokid SDK 应用接入 EverMe 的开发技能和中英日三语图文指南 [@EasonZhu1997](https://github.com/EasonZhu1997)

## 图形与渲染库

- [AIUI Canvas Boost](https://github.com/1977744311/aiui-canvas-boost) - 面向 Rokid AIUI 的通用 Canvas 2D 加速库，支持帧调度、可选双缓冲和用户交互后的优先重绘 [@1977744311](https://github.com/1977744311)
- [AIUI Mono3D](https://github.com/EasonZhu1997/AIUI-Mono3D) - 面向 Rokid AIUI 单色眼镜的 3D 引擎，使用原生 Canvas 与 MoonBit/WebAssembly 光栅化，并包含性能测试和录屏对照 [@EasonZhu1997](https://github.com/EasonZhu1997)
- [AIUI Chuzhao3D](https://github.com/1977744311/aiui-chuzhao3d) - 面向 Rokid AIUI 的轻量级 3D 渲染引擎，用椭球构建风格化模型，在 Canvas 2D 上实现逐像素遮挡和关节动画 [@1977744311](https://github.com/1977744311)

## 示例与实验

- [AIUI 示例集](https://github.com/yodaos-project/AIUI/tree/main/samples) - AIUI 主仓库中的示例项目与演示代码
- [Gyroscope Test](https://github.com/yodaos-project/AIUI/tree/main/samples/gyroscope-test) - 测试 AIUI 的陀螺仪功能
- [3DoF 空间菜单](https://github.com/twinkle10010/aiui-3dof-spatial-menu) - 利用 IMU 四元数和透视投影，在 Canvas 2D 上绘制固定在空间中的面板。转头即可浏览，凝视三秒即可选中 [@twinkle10010](https://github.com/twinkle10010)
- [Voice-Interaction Pet Demo](https://github.com/sengmitnick/aiui-asr-pet-demo) - 展示语音命名与系统唤醒后的语音交互 [@sengmitnick](https://github.com/sengmitnick)
- [Rokid AIUI Lab](https://github.com/saibozhanzhang/rokid-aiui-lab) - 包含二维码扫描智能体、配套的二维码生成工具，以及真机能力实验与笔记 [@saibozhanzhang](https://github.com/saibozhanzhang)

## 开源应用与智能体

### 编程智能体管理

- [prism-aiui](https://github.com/prism-rokid/prism-aiui) - Prism 的 Rokid Glasses AIUI 面板，无需动手即可查看和控制远程 AI 编程智能体会话 [@Eis4TY](https://github.com/Eis4TY)
- [Claude Bridge Glasses](https://github.com/markossssssss/claude-bridge-glasses) - 已公开发布的 AIUI 智能体，可在 Rokid Glasses 上管理 Claude Code 智能体，需在电脑端单独运行 Hub [@markossssssss](https://github.com/markossssssss)

### 个人助手与实用工具

- [rokid-muse-aiui](https://github.com/Eis4TY/rokid-muse-aiui) - 通过 Muse Gadgets 和 Rokid AIUI 框架将 Meta Muse 连接到 Rokid 眼镜 [@Eis4TY](https://github.com/Eis4TY)
- [photodelaiuiagent](https://github.com/osagem/photodelaiuiagent) - Rokid Glasses 上的「照片删除」智能体，通过本机 DCIM 桥访问系统相册，支持用语音和镜腿手势浏览、播放和删除媒体文件 [@osagem](https://github.com/osagem)
- [Kavi](https://github.com/zrg-team/rokid-personal-assistant) - AIUI 语音日历助手，通过 Supabase 和 Composio 实现端到端 Google Calendar 集成 [@zrg-team](https://github.com/zrg-team)

### 运动与户外

- [AIUI Sports Agents](https://github.com/EasonZhu1997/AIUI-Sports-Agents) - 跑步、单车和划船机三个 AIUI 应用共用的源码仓库 [@EasonZhu1997](https://github.com/EasonZhu1997)
- [SkyMate](https://github.com/catcatcat23/my-aiui-chat-agent) - 面向 Rokid AI Glasses 的观星智能体 [@catcatcat23](https://github.com/catcatcat23)

### 学习与游戏

- [Cube Coach（魔方教练）](https://github.com/guiguihui/Rokid_Cube_Copilot) - AIUI 魔方教练，支持摄像头判色、本地求解与语音分步引导 [@guiguihui](https://github.com/guiguihui)
- [历史穿越者](https://github.com/ymanMax/history-timewalker) - 通过时空穿越体验历史知识闯关和问答，还可在时光倒流模式下重做错题 [@ymanMax](https://github.com/ymanMax)
- [AIUI 头控弹珠机](https://github.com/andaoking/aiui-pinball) - 为 Rokid AIUI 设备设计的单场景体感弹珠游戏 [@andaoking](https://github.com/andaoking)

## 实践文章

- [AIUI 里的焦点与跳转机制：用 Ink、状态机和本地服务组织交互](https://mp.weixin.qq.com/s/ndZ3XwePXrgZt2esQALkHw)（若城）
- [乐奇AIUI音频失效排查实战：到底是你哑了，还是我聋了？怎么没声？](https://forum.rokid.com/post/detail/3636)（Unievolve999）

## 贡献

欢迎提交 PR，补充更多高质量的 AIUI 官方资源、项目案例与生态工具。
