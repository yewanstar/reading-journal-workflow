![阅读室 · Reading Journal Workflow](docs/cover.png)

[English](docs/english.md) · [实例](examples/README.md) · [模板](references/run-template.md) · [接入](references/project-adaptation.md) · [SKILL.md](SKILL.md)

# 上期做到哪儿了？

这套**周刊编辑流程和交接模板**可以接入你已有的博客或阅读项目。把上期的草稿、字幕和候选链接交给助手，接着核对出处、写导读，为下一期留一份待办清单。

下面是阅读室「漫游」栏目的历史截图。仓库不含站点程序、文章库和账号。

![阅读室历史页面，漫游栏目内展示原作图像、中文导读、作者信息和原文入口](examples/images/桌面-漫游.jpg)

[放大看栏目原图](examples/images/桌面-漫游.jpg) · [查看交接实例](examples/README.md)

## 周五收工，周一怎么接着做？

假设这期还有三篇稿件没发。给每一篇留一句话，下一位编辑就知道先做什么。

| 周五留下的状态 | 周一接着做 |
| --- | --- |
| A 已成稿，本地构建成功 | 补图注，检查手机预览，发布后再访问文章链接 |
| B 有完整字幕，还没有导读 | 沿用字幕，核对原视频和引用位置，再写导读 |
| C 只保存了来源链接 | 留在候选队列，补取正文，暂不向后移动采集截止点 |

[看填好的交接记录](examples/README.md) · [复制空白模板](references/run-template.md)

## 开始使用

在 Codex 项目目录里运行下面的 [Skills CLI](https://github.com/vercel-labs/skills) 命令（Node.js 22.20+）。其他助手可以直接读完整仓库里的 [SKILL.md](SKILL.md)，再按示例描述任务。

```sh
npx skills add yewanstar/reading-journal-workflow -a codex
```

第一次试用，给助手一个素材文件夹就能开始整理。有往期记录和候选清单时一并提供，等到需要生成网站时再接入构建命令。

```text
请使用 $reading-journal-workflow
接续这期周刊。
先读上期交接记录和候选目录。
已有字幕不要重复下载。
核对原文链接、作者和图注，再写导读。
保留未处理的条目并写明原因。
说明下次从哪里接手。
本轮只做本地稿，不发布。
```

## 什么时候能写“已发布”

- **内容**　标题、正文、图注和来源逐项对过，原文入口指向正确的作品。
- **网站**　构建成功后再检查搜索结果、重复卡片和手机排版。发布后，还要访问实际文章链接。
- **离线版**　打开导出的文件，检查正文和图片。没有在目标阅读器里打开过，就保留这项待测记录。

已有站点按[工程适配指南](references/project-adaptation.md)接入自己的构建命令、反馈接口和发布目标。需要根据反馈推荐新内容时，先完成反馈同步。详细范围见[分享说明](PORTABILITY.md)。

---

**Yewanstar**　[旅行网站](https://github.com/yewanstar/travel-site-kit) · [客户汇报](https://github.com/yewanstar/client-ppt-workflow) · [PPT 还原](https://github.com/yewanstar/ppt-image-hybrid-rebuild) · [标书编制](https://github.com/yewanstar/bid-writing) · [文档检索](https://github.com/yewanstar/read-local-documents) · **阅读室**
