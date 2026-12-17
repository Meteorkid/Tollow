[![License: Source-Available Non-Commercial](https://img.shields.io/badge/license-source--available%20non--commercial-orange)](./LICENSE)
[![Version](https://img.shields.io/badge/version-1.1.1-blue.svg)]()

# Tollow

> 像临摹字帖一样练打字 — 支持导入图书和文本文件的在线打字练习应用

> 下载 · 文档 · 更新：<https://www.imagentx.top/zh/products/tollow>

> **状态说明**：本独立仓库已归档，仅作历史源码留存，不再作为主要发布渠道。Tollow 的主要版本为 imagentx.top 站内版（`/apps/tollow`），新功能、试用与授权均以站内版为准。

## 功能

- **文件导入**：支持 `.txt` 和 `.epub` 格式文件上传（拖拽或选择）
- **实时打字练习**：边看文本边打字，光标在文字之前，像临摹字帖
- **实时统计**：WPM（每分钟词数）、准确率、错误数、耗时、进度条
- **错误检测**：实时高亮显示打字错误和正确字符
- **暂停/继续**：随时暂停练习，不影响进度
- **响应式设计**：桌面端、平板端、移动端自适应

## 截图

### 书库首页

![书库首页](docs/screenshots/tollow-library.png)

### 打字练习

![打字练习](docs/screenshots/tollow-practice.png)

### 数据分析面板

![数据分析面板](docs/screenshots/tollow-analytics.png)

## 技术栈

| 层 | 技术 |
|---|---|
| 前端框架 | React 18 + TypeScript |
| 构建工具 | Vite |
| 样式 | CSS3 + 响应式设计 |
| 文件处理 | FileReader API + epub.js |

## 快速开始

```bash
# 克隆仓库
git clone https://github.com/Meteorkid/Tollow.git
cd Tollow

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

访问 http://localhost:4000

### 构建生产版本

```bash
npm run build
```

## 使用方法

1. **上传文件**：拖拽或选择 `.txt` / `.epub` 文件
2. **开始练习**：点击"开始练习"按钮
3. **打字练习**：在输入框中开始打字，实时查看进度
4. **查看统计**：实时查看 WPM、准确率等数据
5. **完成练习**：完成后查看最终成绩

## 项目结构

```
Tollow/
├── public/
├── src/
│   ├── components/
│   │   ├── Header.tsx           # 页面头部
│   │   ├── FileUpload.tsx       # 文件上传组件
│   │   ├── TypingPractice.tsx   # 打字练习主界面
│   │   └── TypingStats.tsx      # 统计显示
│   ├── types.ts                 # TypeScript 类型定义
│   ├── App.tsx                  # 主应用组件
│   ├── main.tsx                 # 应用入口
│   └── index.css                # 全局样式
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## 核心功能

### 文件上传
- 支持拖拽上传
- 自动识别文件格式（txt / epub）
- 错误处理和用户提示

### 打字练习
- 实时字符对比
- 错误高亮显示
- 进度跟踪
- 暂停/继续功能

### 统计功能
- WPM（每分钟词数）
- 准确率计算
- 错误统计
- 时间记录
- 进度条显示

## 响应式支持

| 端 | 体验 |
|---|---|
| 桌面端 | 完整功能体验 |
| 平板端 | 适配中等屏幕 |
| 移动端 | 优化触摸操作 |

## 未来计划

- [ ] 用户账户系统
- [ ] 练习历史记录
- [ ] 更多文件格式支持
- [ ] 社交功能
- [ ] 排行榜系统

## 试用与激活（站内版定位）

- **站内版为主**：7 天试用与激活码机制定位在 imagentx.top 站内版（`/apps/tollow`）实现与运营；本归档独立仓不新增硬性锁定代码，避免与站内版双线维护。
- **试用**：站内版首次使用提供 7 天试用；试用期内可完整体验付费功能。试用到期后锁定付费功能，但保留用户数据与激活入口，不删除练习记录。
- **激活码**：试用到期后可输入激活码解锁付费功能；激活、解绑与离线宽限以站内版授权服务为准。直接售卖软件对应的激活码，不另设兑换码；不代注册、不索要密码、不售卖账号。
- **建议价（待确认）**：Web 版建议价 ¥6.9（买断口径待最终确认），正式价格以 imagentx.top 产品页公示为准。在价格定版与授权服务上线前，不应把本说明视为已开售承诺。
- **旧版权利不受影响**：见下方 License 版本说明，v1.1.0 的 Apache-2.0 授权不可撤销，旧版可依法免费使用；试用/激活只适用于站内版及 v1.1.1 起的新版本权益，不能宣称全部版本收费。

## License

[源码可用 · 非商业许可证](LICENSE)（自 v1.1.1 起适用）

- v1.1.1 起：自定义源码可用、非商业许可证，商业使用需单独取得商业授权，详见 [LICENSE](LICENSE)。
- v1.1.0：曾以 Apache-2.0 发布，该版本及其 Zenodo 归档（DOI 10.5281/zenodo.24414914）的授权已经生效且不可撤销；取得 v1.1.0 的用户可继续按 Apache-2.0 条款合法免费使用该旧版，本仓库后续许可证变更不追溯收回该权利。
