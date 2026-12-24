![阅读室 · Reading Journal Workflow](docs/cover.png)

[English](docs/english.md) · [实例](examples/README.md) · [模板](references/run-template.md) · [接入](references/project-adaptation.md) · [SKILL.md](SKILL.md)

# 上期做到哪儿了？

做周刊最容易漏掉的，往往是上期已经找到、还没来得及处理的好文章。这个 Skill 帮你接着用已有的字幕和草稿，核对出处，把本期刊物送到读者面前，也替下一期留下清楚的记录。

![阅读室历史页面，漫游栏目内展示原作图像、中文导读、作者信息和原文入口](examples/images/桌面-漫游.jpg)

这是既有阅读室的「漫游」栏目。原作、中文导读和原文入口放在一起，读者可以顺着导读回到来源。**仓库提供编辑流程和交接模板**，接入你自己的博客、周刊或阅读项目。站点应用、文章库和账号均由你提供。

## 看一次没做完的周刊

假设周五收工，编辑手里有三篇材料。周一接手的人应该从哪里开始？

| 周五留下的状态 | 周一接着做 |
| --- | --- |
| A 已成稿，本地构建成功 | 补图注，检查手机预览，发布后再访问文章链接 |
| B 有完整字幕，还没有导读 | 沿用字幕，核对原视频和引用位置，再写导读 |
| C 只保存了来源链接 | 留在候选队列，补取正文，暂不向后移动采集截止点 |

[看填好的交接记录](examples/README.md) · [复制空白模板](references/run-template.md)

## 开始使用

用 [Skills CLI](https://github.com/vercel-labs/skills)（Node.js 22.20+）安装，或让助手直接读取本仓库的 [SKILL.md](SKILL.md)。

```sh
npx skills add yewanstar/reading-journal-workflow -a codex
```

第一次使用时，把栏目目录、上期记录、候选队列和构建说明交给助手。只有素材文件夹也可以先做整理。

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
