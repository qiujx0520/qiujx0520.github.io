# Junxiang Qiu — Academic Homepage

全英文学术主页，采用顶部导航、左侧个人资料、右侧内容的模板布局。原生 HTML/CSS，无需安装依赖或运行构建命令。

预期地址：**https://qiujx0520.github.io/**。本地生成文件不代表已经发布。

## 本地预览

双击 `index.html`，用浏览器打开即可。所有样式与照片均保存在本地，预览不依赖第三方字体、脚本或 CDN。

## 发布到 GitHub Pages

1. 登录账号 **qiujx0520**，新建一个 **Public** 仓库，名称必须是 **qiujx0520.github.io**。
2. 在空仓库点击 **uploading an existing file**，或者在已有仓库选择 **Add file → Upload files**。
3. 上传本目录里的 `index.html`、完整 `assets` 文件夹、`.nojekyll`、`robots.txt`、`sitemap.xml` 和 `README.md`。文件必须直接位于仓库根目录，不要再套一层 `qiujx0520.github.io` 文件夹。隐藏文件可通过命令行上传；本网站不使用 Jekyll，`.nojekyll` 用于明确跳过 Jekyll 处理。
4. 提交后进入 **Settings → Pages**。
5. 将 **Source** 设为 **Deploy from a branch**，选择 **main** 分支和 **/(root)**，点击 **Save**。
6. 等待 Pages 部署完成，再访问 https://qiujx0520.github.io/。发布进度可以在 **Actions** 查看。

## 内容维护

- `index.html`：个人介绍、论文、新闻、教育、实习及奖项。按 HTML 注释和 section 的 id 定位栏目。
- `assets/style.css`：页面样式，包含手机屏幕适配与打印样式。
- `assets/portrait.jpg`：从用户提供的简历提取并裁剪的个人照片，可以换成自己的正方形照片。
- `assets/favicon.svg`：浏览器标签页图标。
- 修改内容后，顺手更新页脚的 `Last updated`。

## 首次发布前的内容核对

- 英文姓名使用 **Junxiang Qiu**；Google Scholar 地址来自简历中的链接。
- 简介、论文录用状态、奖项及在投稿件状态来自简历；导师姓名、经历和奖项的英文表述请按自己采用的正式写法核对。
- 所有论文统一采用“标题、作者、会议或投稿状态、简介”的格式，原有六篇的完整作者及顺序已按同级 `Paper` 文件夹中的 PDF 核对；CH-Cache 已按 arXiv 页面核对。Publications 和 Manuscripts 的完整作者列表中仅 **Junxiang Qiu** 加粗，其他作者使用普通文本，不再使用 `et al.` 简写。
- 论文标题使用纯文本，不显示 Paper/Code 链接或按钮。
- `Manuscripts` 包含 **CH-Cache**（arXiv 预印本、共一）和 **HERO-MoE**（Under review）。CH-Cache 的标题、完整作者及摘要依据 https://arxiv.org/abs/2611.37217 ，首次提交于 2026-11-27，共一身份由用户确认；未将预印本列入录用 News。**BeCARE** 已按用户确认的录用结果移入 `Publications`，标为 **AAAI 2027 · Co-first author**。
- 未将原始实习简历复制到网站，也没有添加 CV 下载按钮。后续如需公开简历，请先准备公开版文件，再添加链接。

此网站独立编写 HTML/CSS，布局参考用户指定的 https://weberlyu.github.io/，未复制对方的个人内容或照片。

## 后续编辑与 News 维护

- 以用户于 2026 年 12 月 2 日最新粘贴的 HTML 为本次修改基准，保留其简介、邮箱显示、经历、教育和奖项调整。后续修改请基于当前 `index.html`，不要恢复旧版本。
- `News` 只记录一作或共一论文的录用消息，每篇单列，按官方录用通知月份倒序排列，不使用会议举办月份，也不在 News 中添加入学或实习经历。
- 每条统一为 `One first-author paper, <strong>论文简称</strong>, was accepted to <strong>会议及年份</strong>.`；共一使用 `co-first-author`。论文简称依次为 BeCARE、PHSA、EOC、GOC、MGCT。
- 日期依据以下官网通知日，网页只显示年月：

| 会议 | 官方录用通知日 | 来源 |
|---|---|---|
| AAAI 2027 | 2026-11-30 | https://aaai.org/conference/aaai/aaai-27/ |
| NeurIPS 2026 | 2026-09-24 | https://neurips.cc/Conferences/2026/Dates |
| ACM MM 2025 | 2025-07-04 | https://acmmm2025.org/important-dates/ |
| ICCV 2025 | 2025-06-26 | https://iccv.thecvf.com/Conferences/2025/CallForPapers |
| NAACL 2025 | 2025-01-22 | https://2025.naacl.org/calls/papers/ |
