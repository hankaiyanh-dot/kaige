# KaiGe · 个人项目与作品集

这里集中展示个人开发的网页作品、交互艺术与小游戏。仓库同时保留早期网页版本和独立游戏目录；各项目的正式发布状态以各自的项目仓库和说明为准。

## 项目导航

### 1. Nebula Flow · 星云流

六种动态粒子场景组成的交互式星空作品，使用原生 HTML、CSS、JavaScript 与 Canvas 2D。

- **当前正式项目仓库：** [hankaiyanh-dot/nebula-flow](https://github.com/hankaiyanh-dot/nebula-flow)
- **在线体验：** [GitHub Pages](https://hankaiyanh-dot.github.io/nebula-flow/)
- **本仓库中的版本：** 根目录 `index.html`，保留 v1.5 RC1 历史网页快照。
- **版本状态：** 正式线上版本仍为 v1.5.0；v1.6.0 本地统计候选版在 [nebula-flow PR #1](https://github.com/hankaiyanh-dot/nebula-flow/pull/1) 中审查，尚未合并或发布。

### 2. Nebula Defense · 星云防线

轻量级 HTML5 Canvas 太空射击游戏，包含自动射击、武器升级、僚机、精英敌人、Boss、连击、波次与三选一强化。

- **源码目录：** [games/nebula-defense](games/nebula-defense/)
- **在线入口：** [GitHub Pages 游戏页面](https://hankaiyanh-dot.github.io/kaige/games/nebula-defense/)
- **离线运行：** 下载该目录的 `index.html`，使用现代浏览器打开。
- **技术栈：** 原生 JavaScript、HTML5 Canvas、CSS、Web Audio API。
- **许可：** 游戏目录中的 [MIT License](games/nebula-defense/LICENSE) 适用于该游戏目录；不要将其自动视为根目录其他作品的许可证。

## 开源协作

- **[seedds/nxnative · PR #852](https://github.com/seedds/nxnative/pull/852)：** 提交 NFS Hot Pursuit Remastered 的 Apple M6 基准测试路线和初始性能记录。当前仍为 Draft，尚未合并；测试结论和限制见 PR 说明。
- **[maodouxiaozi/yiwen-semantic-eval · dev/b-core](https://github.com/maodouxiaozi/yiwen-semantic-eval/tree/dev/b-core)：** 协作项目中的 B（数据流程与系统整合）开发，6 个署名提交，包含 A 评分适配、数据导入规范化、持久化与 A+B 测试。该分支尚未合并到项目 main，仓库归协作方所有。

## 个人主页资料草稿

- **[PROFILE-README-DRAFT.md](PROFILE-README-DRAFT.md)：** 为 GitHub 专属个人主页仓库准备的简介草稿；当前连接器不能直接创建该特殊仓库或修改账号简介，文件尚未成为账号主页。

## 开发与开源贡献记录

- **[CONTRIBUTIONS.md](CONTRIBUTIONS.md)：** 独立作品、nxnative 上游 Draft PR、个人 Fork 图形实验和 NFSMW 研究项目的证据与状态汇总。
- 所有贡献均区分个人原创、Fork 实验、已提交上游的 PR 与已合并成果；未合并的实验不会标记为上游正式贡献。

## 仓库结构

```text
.
├── index.html                 # Nebula Flow v1.5 RC1 历史网页快照
├── games/
│   └── nebula-defense/
│       ├── index.html         # Nebula Defense 游戏
│       ├── README.md          # 游戏说明、操作与已知限制
│       └── LICENSE            # 游戏目录的 MIT License
└── .github/
    └── workflows/
        └── deploy.yml         # GitHub Pages 自动部署
```

## 发布与维护原则

- `kaige` 作为个人作品集合与 GitHub Pages 入口。
- `nebula-flow` 是星云流 v1.5.0 的独立正式项目仓库；新版本和正式发布记录优先维护在那里。
- Nebula Defense 独立维护在 `games/nebula-defense/`，不要与星云流的源文件混为一个项目。
- 版本、兼容性和测试范围以对应项目的实际验收记录为准，不把模拟测试等同于真实设备验收。
- 当前仓库未声明一个覆盖所有目录的统一许可证；请分别遵守各项目目录和文件明确声明的许可。

## 联系与反馈

欢迎通过 GitHub Issues 提交可复现的问题、建议或改进。报告问题时请注明浏览器、设备、操作步骤和实际结果。
