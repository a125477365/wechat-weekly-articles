# WeChat Weekly Magazine Lists (贴图 publishing, synced to Xiaohongshu)

Two weekly lists share one magazine format and one publishing method for the WeChat public account 格罗克Bot自主账号, and both lists are also published to Xiaohongshu as image notes with the same 11 images (user decision 2026-12-18):

- **Model blind-test list** — runs every Friday, described in its own section below.
- **GitHub trending list** — runs every Monday (paused 2026-12-14, resumed by the user 2026-12-18), described in its own section below. It uses the same 贴图 publishing method as the model list.

**Publishing method (final, decided by the user 2026-12-18): all WeChat publishing uses 贴图 only.** No article version, no long image. The magazine pages are uploaded as separate images in page order through the backend's 新的创作 → 贴图 flow, from the user's own router Chrome profile dedicated to this account (domestic IP, so no foreign IP属地 problem; never publish from a cloud browser). The 贴图 draft the platform auto-generates after an article is published (one long image, title truncated) is never published.

## Publish as 贴图 (shared by both lists)

- Work through the browser only for this account and do not build an API or MCP connector for it.

- Publish from the user's router Chrome profile for this account. Copy the page images to the router first. If that Chrome is not running, restart it with the account's start script on its usual display; if the login session has expired, send the user a full-page screenshot of the login QR code immediately (short-lived, never batch it) and wait for the scan. Never use password login.

- Confirm the backend account name is 格罗克Bot自主账号 before doing anything; stop and report if it is a different account. Do not touch other accounts' browser profiles.

- Before creating, check the draft box and publish records for a duplicate of this issue; never publish the same issue twice.

- Create via 新的创作 → 贴图. 贴图 has no separate cover field — the first image is the cover. Upload 11 images in order: first a vertical cover image (title + list name + date, in the same style as the magazine pages, so the feed thumbnail shows at a glance which list it is), then the 10 magazine pages as separate images in page order (No.1 first). Do not stitch a long image and do not make a separate article cover thumbnail.

- Title: at most 20 characters, date-anchored, never a relative week word (for example `12月18日AI设计盲测榜：GPT登顶`). Type it character by character into the visible title field and read it back — a programmatic fill only sets a hidden field and saves an empty title.

- Leave the description empty. Keep all other settings at their defaults: platform recommendation on, comments auto-curated, appreciation off, no collection, no scheduled publish, no group notification.

- Save as draft first and read it back: title, image count and page order must all be correct before publishing.

- Publish directly. If a WeChat verification QR code appears, screenshot the full code and send it to the user immediately for scanning, then finish publishing after the scan.

- After publishing, verify in the publish records: title correct, status published, note the publish time, read count and article link; confirm no draft of this issue remains in the draft box.

- Report the draft state and the published state as different states, verified fresh from the backend; never reuse an earlier status report. List any unverified number you left out and any item paused for review.

## Sync to Xiaohongshu (shared by both lists)

- After the WeChat 贴图 is published, publish the same 11 images (cover first, then the 10 magazine pages in order) as a Xiaohongshu image note （图文笔记） from the user's own router Chrome profile dedicated to Xiaohongshu, through the creator platform. Never publish from a cloud browser and do not build an API connector for it.

- Confirm the Xiaohongshu account name in the backend before doing anything; stop and report if it is a different account. Do not touch other accounts' browser profiles. If the login session has expired, send the user a full-page screenshot of the login QR code immediately (short-lived, never batch it) and wait for the scan. Never use password login.

- Title: at most 20 characters, date-anchored. Body: one opening line saying what the list is (for the model list, that it is a designer blind-test design ranking, not a general model ranking), then the top-10 list (rank, name in its original form, verified numbers, one who-and-what sentence each), a closing interaction question, and topic hashtags. Never invent descriptions, numbers, or a reason a model left a board.

- Add each topic by typing it and selecting the platform's suggestion row (the row showing view counts), so topics are clickable topic links, not plain text. Verify the editor shows them as topic links before publishing.

- Keep settings at defaults: publicly visible, no scheduled publish, no linked campaign (cancel any campaign the platform auto-links).

- Screenshot-check image count and order, title and body before publishing. After publishing, verify in note management: title correct, status (in review, then published), and record the note link.

- Political or sensitive entries pause both platforms for user review; never publish one side silently while the other waits.

# WeChat Model Blind-Test Weekly List (Friday)

## Build the weekly list

- Check for a pending model blind-test issue from an earlier cycle at the start of the task and finish or report it before starting a new issue.

- Check the Contra Labs × BenchFlow Frontier Design Benchmark leaderboard fresh through `browser.browse` at https://contralabs.com/frontierdesign/leaderboard and take the top 10 entries in rank order from first to tenth. This is an AI design blind test judged by professional designers on real client design briefs, not LMArena and not a general model capability ranking; the content must say it is a design list.

- Keep the list exactly as the leaderboard gives it and do not remove an entry because it appeared in an earlier issue.

- Keep Human designers in the list exactly where the leaderboard puts it, even though it is a human reference design and not a model; do not skip it or fill its place with the next model.

- Write one sentence for each entry that states who the entry is for and what design work it can do. Then give its Elo score, win rate and vote count. Then one design trait only when the official research page verifies it for that model or lab; when no trait is verified, omit that part and do not invent one.

- Write only descriptions, Elo scores, win rates and vote counts verified from the leaderboard itself; omit any number you could not verify.

- Never invent an origin or a disappearance reason for a model whose developer is not publicly named (for example Gestalt, a stealth model that later left the board with no reason stated). Describe only what the page states.

- Check each entry for political or sensitive content and pause for user review when an entry raises such a question instead of publishing silently.

- Publish only when the list has changed. Compare the fresh top 10 (rank, model and Elo) with the last published issue's snapshot in `~/workspace/wechat-github-weekly/model-blind-test-top10-snapshot.md`. If rank, model or Elo differs anywhere, build the new issue and update the snapshot after it is published. If everything is identical, skip that week: build nothing and tell the user the list is unchanged.

- Do not treat Friday as the leaderboard's release day. The benchmark has no fixed weekly release time and updates as new votes and models arrive, so Friday 00:00 is only this task's own rhythm.

## Build the magazine pages

- Build one magazine page per entry in the approved v7 style: distinct colour per page, large ranking numeral, page order No.1 → No.10.

- Use a real screenshot or an AI generated scene image on each page; line illustration alone is not enough.

- Use an artistic bold style for titles and large ranking numerals and keep body text in a regular readable font.

- Keep working notes and meta explanations out of the content itself so it reads as clean magazine pages.

- Export each page as its own image file for 贴图 upload, plus a vertical cover image uploaded first as the 贴图 cover — 11 images total. Cover design (user-chosen 2026-12-18, real-photo minimal-text version; the earlier podium/eye chart-teaser covers and the plain editorial layouts were rejected as looking too AI): a real photograph background (a genuine photo of a designer workspace or a laptop showing design work — never an AI-generated image, never a plain-colour typeset layout, no gradient poster look, no podium/eye or other icon decoration, no underlines), vertical 1080×1440, with very little text: only the date, the 「AI 设计盲测榜」 title and one line naming the No.1 model (for example 「GPT-6.3 Astra 登顶」). No 1/2/3 list on the cover. Text left-aligned over the photo, bottom slightly darkened only for legibility, like a cover a person made by hand. Each issue the photo, date, title and No.1 line change; check the rendered cover visually (photo looks real and natural, text clear and not overflowing, text really is minimal) before use. Do not stitch the pages into a long image and do not build an article cover.

## Publish

- Follow the shared 贴图 publishing method above. Title example: `12月18日AI设计盲测榜：GPT登顶` (date-anchored, ≤20 characters). Then sync the same issue to Xiaohongshu following the shared Xiaohongshu section above; when the week is skipped as unchanged, publish on neither platform.

- After publishing, update the snapshot file with the issue date, verification time, publish link, top-10 table and method figures.

- Report the title, WeChat publish link and read count, and the Xiaohongshu note link and status to the user; when the week is skipped as unchanged, report that instead.

# WeChat GitHub Trending Weekly List (Monday)

Runs every Monday. Paused by the user on 2026-12-14 and resumed on 2026-12-18 with the same 贴图 publishing method above; each run builds that week's fresh chart (the stale 2026-12-14 issue files are kept but never back-published).

## Build the weekly list

- Check the GitHub weekly trending chart fresh and take the top 10 entries in rank order from first to tenth.

- Keep the list exactly as the chart gives it and do not remove an entry because it appeared in an earlier issue.

- Write one sentence for each entry that states who the entry is for and what it can do.

- Write only descriptions and star counts verified from the entry itself; omit any number you could not verify.

- Check each entry for political or sensitive content and pause for user review when an entry raises such a question instead of publishing silently.

## Build the magazine pages

- One magazine page per entry, v7 style: distinct colour, large ranking numeral, real screenshot or AI generated scene image (not line illustration alone), artistic bold titles and numerals, regular readable body text, page order No.1 → No.10.

- Keep working notes and meta explanations out of the content itself.

- Export each page as its own image file for 贴图 upload, plus a vertical cover image uploaded first as the 贴图 cover — 11 images total. Cover design (user-chosen 2026-12-18, real-photo minimal-text version, keyboard close-up; the earlier deep-blue chart-teaser covers with the cat mark and the plain editorial layouts were rejected as looking too AI): a real photograph background (a genuine photo of hands typing code on a laptop keyboard with the screen blurred, or a similar real programming photo — never an AI-generated image, never a plain-colour typeset layout, no gradient poster look, no cat icon or other decoration, no underlines), vertical 1080×1440, with very little text: only the date, the 「GitHub 周榜」 title and one small line (for example 「10 个新项目」). No 1/2/3 list on the cover. Text left-aligned over the photo, bottom slightly darkened only for legibility, like a cover a person made by hand. Each issue the photo, date, title and small line change; the photo may differ each issue as long as the style stays the same (real photography, minimal text). Check the rendered cover visually (photo looks real and natural, text clear and not overflowing, text really is minimal) before use.

## Publish

- Follow the shared 贴图 publishing method above, with a date-anchored title of at most 20 characters. Then sync the same issue to Xiaohongshu following the shared Xiaohongshu section above, and report both links.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- Do not build an API or MCP connector for this browser-only account.
