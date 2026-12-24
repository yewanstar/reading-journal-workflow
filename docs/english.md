![Reading Journal Workflow](cover.png)

[简体中文](../README.md) · [Sample handoff (ZH)](../examples/README.md) · [Blank template (ZH)](../references/run-template.md) · [Agent instructions (ZH)](../SKILL.md)

# Pick up the next issue where you left off

Start with last week’s unfinished drafts, transcripts and saved links. This editorial workflow guides an agent through checking sources, drafting introductions and leaving the next editor a list of unfinished stories.

This repository provides instructions and a handoff template for your own site. The screenshot below shows an earlier reading room project. The application and content library are not included.

![An earlier reading room page with an artwork, a Chinese introduction and a link to the source](../examples/images/桌面-漫游.jpg)

## Try a local handoff

For Codex, run this in your project with [Skills CLI](https://github.com/vercel-labs/skills) (Node.js 22.20+). Other agents can read [SKILL.md](../SKILL.md) from a full checkout.

```sh
npx skills add yewanstar/reading-journal-workflow -a codex
```

Start with a folder of source material. Include the previous handoff and candidate list if available.

> Use $reading-journal-workflow to continue this issue. Read the latest handoff and local candidate list, reuse existing transcripts and check authors, captions and original links. Keep unfinished entries in the queue. Prepare a draft and a handoff without publishing.

## A useful record for Monday

| Friday's state | Next action |
| --- | --- |
| A has a draft and a successful local build | Verify captions and mobile layout. Check the published URL after release. |
| B has a complete transcript | Check the quotes against the original video before writing. |
| C has a URL only | Keep it queued and retain the last collection checkpoint. |

When adapting the workflow, record your source folders, build steps and publishing destination in your project. Track local builds, live links and offline reading checks separately.

[Project setup](../references/project-adaptation.md) · [Package scope](../PORTABILITY.md) · [Worked Chinese handoff](../examples/README.md)

---

**Yewanstar**　[Travel](https://github.com/yewanstar/travel-site-kit) · [Presentations](https://github.com/yewanstar/client-ppt-workflow) · [Slide reconstruction](https://github.com/yewanstar/ppt-image-hybrid-rebuild) · [Bids](https://github.com/yewanstar/bid-writing) · [Document search](https://github.com/yewanstar/read-local-documents) · **Reading journal**
