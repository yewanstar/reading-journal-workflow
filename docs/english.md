![Reading Journal Workflow](cover.png)

[简体中文](../README.md) · [Sample handoff](../examples/README.md) · [Blank template](../references/run-template.md) · [Agent instructions](../SKILL.md)

# Pick up the next issue where you left off

A weekly digest often ends with a finished article, a transcript waiting for edits and a saved link nobody has read yet. This skill helps the next editor use those files, preserve the queue and check what readers can actually open.

![An earlier reading room page with an artwork, a Chinese introduction and a link to the source](../examples/images/桌面-漫游.jpg)

This is a historical interface from an existing project. The repository ships an editorial workflow and a handoff template. Bring your own site, content, permissions and publishing tools.

## Try a local handoff

The [Skills CLI](https://github.com/vercel-labs/skills) requires Node.js 22.20+.

```sh
npx skills add yewanstar/reading-journal-workflow -a codex
```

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
